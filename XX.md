# NUT-XX: Hybrid Post-Quantum Blind Signatures

`optional`

`depends on: NUT-00, NUT-01, NUT-02, NUT-04, NUT-20`

`uses: NUT-06, NUT-08, NUT-09, NUT-10, NUT-13, NUT-22`

---

This specification defines **Keyset V4 (version byte `03`)**, extending Cashu's [v3 BLS12-381 + Nutroot][00] protocol with hybrid post-quantum blind signatures.

A v4 proof carries two blind signatures bound to the same `(keyset_id, amount, secret)`: the classical [BLS12-381 blind signature](00.md#pairing-based-bls-blind-signatures) (`C`) and a publicly verifiable post-quantum blind signature (`C_pq`) using [PoMFRIT](https://eprint.iacr.org/2026/109) with [UOV](https://www.uovsig.org) and [FAEST](https://faest.info). Both halves **MUST** verify on issuance, receive, and spend, so forging ecash requires breaking **both** BLS12-381 **and** UOV/FAEST.

## How It Works

In classical Cashu, blinding works by algebra (`Alice` multiplies by `r`, `Bob` signs, `Alice` divides `r` back out). Post-quantum signatures like UOV do not have that cancel-out property, so PoMFRIT uses a 1-round-trip **Commit -> Sign -> Prove** flow alongside BLS12-381:

1. **Commit (`Alice`):** `Alice` seals her secret `x` inside a hash commitment `B_pq = SHAKE256(PQ_COM_DST || x || r_pq, 48)` using a random 32-byte `r_pq` and sends `(B_, B_pq)` to `Bob`. To `Bob`, `B_pq` looks like random bytes.
2. **Sign (`Bob`):** `Bob` signs `B_pq` together with `(keyset_id, amount)` using plain UOV (`ov-Ip-pkc`), returning a 128-byte raw signature `C_pq_` alongside `C_`.
3. **Prove (`Alice`):** `Alice` cannot reveal `C_pq_` or `B_pq` when spending because `Bob` saw them during signing and could link issuance to spend. Instead, `Alice` keeps `(r_pq, salt, s)` private and generates a compact `~4.3 KB` [VOLE-in-the-Head](https://eprint.iacr.org/2023/996) zero-knowledge proof `C_pq` proving she holds a valid mint signature on `B_pq` for `(keyset_id, amount, x)`.
4. **Verify (`Carol` and `Bob`):** Anyone with the keyset's public keys checks both `C` (BLS12-381 pairing) and `C_pq` (`pomfrit_verify`) without learning `r`, `r_pq`, or `C_pq_`.

Because verifying both `SHAKE256` and UOV reduces to small degree-2 equations that [FAEST](https://faest.info) proves efficiently, issuance stays single-request and stateless with **no new HTTP endpoints**.

## Cipher Suites

Every v4 keyset commits to a `cipher_suite` string in its [Keyset ID V4](02.md#keyset-id-v4):

| `cipher_suite`                      | Requirement  | Classical Half  | Post-Quantum Half                                                                                                                                    | PQ Key Size | Raw `C_pq_` | Proof `C_pq` |
| ----------------------------------- | ------------ | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | :---------: | :---------: | :----------: |
| `HYBRID_BLS12_381_POMFRIT_UOV_128S` | **REQUIRED** | BLS12-381 BDHKE | [PoMFRIT](https://eprint.iacr.org/2026/109) with [UOV](https://www.uovsig.org) (`ov-Ip-pkc`) + [FAEST](https://eprint.iacr.org/2023/996) (`EM-128s`) | `43,576 B`  |   `128 B`   |  `~4.3 KB`   |

Wallets **MUST** reject keysets with an unknown `cipher_suite` (error `12004`, [Error Codes][errors]).

Unlike BLS12-381 (one `K_amount` per denomination), a v4 keyset uses **one keyset-level post-quantum keypair `(pk_pq, sk_pq)`** shared across all denominations. Binding `(keyset_id, amount)` into the signed digest prevents reusing a signature across amounts.

## Keyset Discovery and Key Exchange

NUT-XX adds **no new HTTP endpoints**:

- **`GET /v1/info` ([NUT-06][06]):** Signals v4 availability under `"nuts": { "XX": ... }`.
- **`GET /v1/keysets` ([NUT-02][02]) / `GET /v1/auth/blind/keysets` ([NUT-22][22]):** v4 entries include `"cipher_suite"` and `"pq_key_hash"` (`hex_encode(SHA256(pq_key_bytes))`, 64 lowercase hex chars).
- **`GET /v1/keys`, `GET /v1/keys/{keyset_id}` ([NUT-01][01]/[NUT-02][02]) / `GET /v1/auth/blind/keys*` ([NUT-22][22]):** v4 entries in `GetKeysResponse` include `"cipher_suite"` and `"pq_key"` (`base64url_encode(pq_key_bytes)`).

On loading a v4 keyset, wallets **MUST** decode `pq_key_bytes = base64url_decode(pq_key)` (`43,576` bytes), verify `hex_encode(SHA256(pq_key_bytes)) == pq_key_hash` if known, recompute [`derive_keyset_id_v4`](02.md#keyset-id-v4) to verify it equals `id`, and cache `pq_key_bytes` by `id`.

## Functions

- `u32_BE(n)` / `u64_BE(n)`: unsigned 4-byte / 8-byte big-endian integer encoding.
- `hex_encode(b)` / `hex_decode(s)`: lowercase hex encoding / decoding.
- `base64url_encode(b)` / `base64url_decode(s)`: unpadded URL-safe Base64 ([RFC 4648 Section 5](https://www.rfc-editor.org/rfc/rfc4648#section-5)).
- `SHA256(data)`: 32-byte SHA-256 ([NIST FIPS 180-4](https://doi.org/10.6028/NIST.FIPS.180-4)).
- `HMAC_SHA256(key, msg)`: 32-byte HMAC-SHA256 ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)).
- `SHAKE256(data, L)`: `L`-byte SHAKE256 output ([NIST FIPS 202](https://doi.org/10.6028/NIST.FIPS.202)).
- `hash_to_curve_G1(x)` & `e(P, Q)`: BLS12-381 hash-to-curve and pairing ([NUT-00](00.md#pairing-based-bls-blind-signatures)).
- `uov_sign(sk_pq, t, salt) -> s | FAIL`: `ov-Ip-pkc` signing on 44-byte target `t` and 16-byte `salt`, returning a 112-byte signature `s` or `FAIL` ([UOV spec](https://www.uovsig.org)).
- `uov_verify(pk_pq, s, t) -> bool`: `ov-Ip-pkc` verification of 112-byte `s` against 44-byte `t` under 43,576-byte `pk_pq` ([UOV spec](https://www.uovsig.org)).
- `pomfrit_prove(pk_pq, id_bytes, amount, x, r_pq, salt, s) -> C_pq`: produces a `~4.3 KB` [PoMFRIT](https://eprint.iacr.org/2026/109) ([FAEST-EM-128s](https://eprint.iacr.org/2023/996) VOLE-in-the-Head) zero-knowledge proof bound to `(pk_pq, id_bytes, u64_BE(amount), x)` proving knowledge of `(r_pq, salt, s)` satisfying `B_pq = SHAKE256(PQ_COM_DST || x || r_pq, 48)`, `t = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 44)`, and `uov_verify(pk_pq, s, t) == true` (see [`vole-mole`](https://github.com/cloudflareresearch/vole-mole)).
- `pomfrit_verify(pk_pq, id_bytes, amount, x, C_pq) -> bool`: verifies `C_pq` against `(pk_pq, id_bytes, u64_BE(amount), x)` per [PoMFRIT](https://eprint.iacr.org/2026/109) and [FAEST-EM-128s](https://eprint.iacr.org/2023/996).

## Protocol (`HYBRID_BLS12_381_POMFRIT_UOV_128S`)

Inputs: 33-byte [Nutroot secret](00.md#secret-bytes) `x = hex_decode(Proof.secret)`, 33-byte v4 keyset ID `id_bytes`, BLS12-381 blinding scalar `r` ([NUT-13][13] type `0x01`), and independent 32-byte `r_pq` ([NUT-13](13.md#v4-pq-blinding-factor) type `0x04`).

Domain separation tags (ASCII, no trailing null):

```text
PQ_COM_DST  = b"Cashu_PQ_Com_v1"   # 15 bytes
PQ_SIGN_DST = b"Cashu_PQ_Sign_v1"  # 16 bytes
PQ_SALT_DST = b"Cashu_PQ_Salt_v1"  # 16 bytes
```

### 1. Blinding (`Alice`)

```text
Y    = hash_to_curve_G1(x)                       # 48 bytes
B_   = r * Y                                     # 48 bytes
B_pq = SHAKE256(PQ_COM_DST || x || r_pq, 48)     # 48 bytes (80-byte input = 1 SHAKE256 block)
```

`Alice` sends `BlindedMessage` (setting `"amount": 0` for [NUT-08][08] blank outputs):

```json
{
  "amount": <int>,
  "id": <66-char lowercase hex starting with "03">,
  "B_": <96-char lowercase hex>,
  "B_pq": <96-char lowercase hex>
}
```

### 2. Blind Signing (`Bob`)

After validating the request and confirming `(B_, B_pq)` was never signed before, `Bob` signs both halves:

```text
C_ = a_amount * B_                               # 48 bytes

# Loop ctr = 0, 1, ... until uov_sign succeeds (deterministic for NUT-19 retries):
salt  = HMAC_SHA256(sk_pq, PQ_SALT_DST || id_bytes || u64_BE(amount) || B_pq || u32_BE(ctr))[:16]
t     = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 44)  # 121-byte input = 1 block
s     = uov_sign(sk_pq, t, salt)                 # 112 bytes
C_pq_ = s || salt                                # 128 bytes
```

`Bob` stores `(id, B_, B_pq) -> (amount, C_, C_pq_)` for [NUT-09][09] restore and returns `BlindSignature` (without `dleq`):

```json
{
  "amount": <int>,
  "id": <66-char lowercase hex starting with "03">,
  "C_": <96-char lowercase hex>,
  "C_pq_": <256-char lowercase hex>
}
```

### 3. Unblinding and Proving (`Alice`)

`Alice` **MUST** verify both halves on issuance and reject on any failure:

```text
C = r^-1 * C_
verify e(C, g2) == e(hash_to_curve_G1(x), K_amount)

s    = C_pq_[0:112]
salt = C_pq_[112:128]
t    = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 44)
verify uov_verify(pk_pq, s, t) == true
```

`Alice` **MAY** store `(id, amount, secret, C, r_pq, C_pq_)` (`~290 bytes`) locally and compute `C_pq` lazily when sending or spending:

```text
C_pq = pomfrit_prove(pk_pq, id_bytes, amount, x, r_pq, salt, s)
```

Wallets **MUST NOT** include `dleq` in a v4 `Proof`, and **NEVER** reveal `r`, `r_pq`, `salt`, or `s`.

### 4. Public Verification (`Carol` and `Bob`)

Anyone holding `K_amount` and `pk_pq` verifies a v4 `Proof` `(id, amount, secret, C, C_pq)` by checking **both**:

1. `e(C, g2) == e(hash_to_curve_G1(x), K_amount)` (or [NUT-00 batch verification](00.md#optional-batch-verification)); fail with error `10001`.
2. `pomfrit_verify(pk_pq, id_bytes, amount, x, C_pq) == true`; fail with error `10002`.

## Transaction Transcript and Nutroot Integration

V4 keysets follow all [v3 Nutroot transaction rules](00.md#04---transactions-v3-keysets) with two extra [NUT-00 TLV](00.md#the-transaction-transcript) fields:

- **Proof input (`0x11`):** field `05` = `SHA256(C_pq)` (32 bytes), present **if and only if** the proof uses a v4 (`03`) keyset.
- **Blinded message output (`0x21`):** field `04` = `B_pq` (48 bytes), present **if and only if** the output uses a v4 (`03`) keyset.

Transactions **MUST NOT** repeat `B_pq` across outputs, and mints **MUST** reject previously-seen `B_pq` on non-restore requests (error `10003`, or idempotent return via [NUT-09][09]). Mints **MUST** accept transactions mixing v3 (`02`) and v4 (`03`) elements (or pre-v3 inputs to v4 outputs on `/v1/swap`).

## Mint info setting

The [NUT-06][06] `GET /v1/info` response signals v4 availability under `"nuts"`:

```json
"nuts": {
  "XX": {
    "supported": true,
    "supported_suites": [
      "HYBRID_BLS12_381_POMFRIT_UOV_128S"
    ],
    "preferred_suite": "HYBRID_BLS12_381_POMFRIT_UOV_128S"
  }
}
```

## References

- **PoMFRIT:** C. Baum, M. Beckmann, W. Beullens, S. Mukherjee, C. Rechberger, _Concretely Efficient Blind Signatures Based on VOLE-in-the-Head Proofs and the MAYO Trapdoor_ — [ePrint 2026/109](https://eprint.iacr.org/2026/109), and Cloudflare Research [`vole-mole`](https://github.com/cloudflareresearch/vole-mole)
- **UOV (`ov-Ip-pkc`):** A. Kipnis, J. Patarin, L. Goubin, _Unbalanced Oil and Vinegar Signature Schemes_ (EUROCRYPT 1999) — [DOI 10.1007/3-540-48910-X_15](https://doi.org/10.1007/3-540-48910-X_15), [uovsig.org](https://www.uovsig.org)
- **FAEST / VOLE-in-the-Head:** C. Baum et al., _Publicly Verifiable Zero-Knowledge and Post-Quantum Signatures from VOLE-in-the-Head_ (CRYPTO 2023) — [ePrint 2023/996](https://eprint.iacr.org/2023/996), [faest.info](https://faest.info)
- **Standards:** [NIST FIPS 202](https://doi.org/10.6028/NIST.FIPS.202) (SHAKE256), [NIST FIPS 180-4](https://doi.org/10.6028/NIST.FIPS.180-4) (SHA-256), [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) (HMAC), [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648) (Base64url)

**Note:** See the [test vectors][tests].

[00]: 00.md
[01]: 01.md
[02]: 02.md
[06]: 06.md
[08]: 08.md
[09]: 09.md
[10]: 10.md
[13]: 13.md
[19]: 19.md
[20]: 20.md
[22]: 22.md
[errors]: error_codes.md
[tests]: tests/XX-tests.md
