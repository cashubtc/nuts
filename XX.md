# NUT-XX: Hybrid Post-Quantum Blind Signatures

`optional`

`depends on: NUT-00, NUT-01, NUT-02, NUT-04, NUT-20`

`uses: NUT-03, NUT-05, NUT-06, NUT-08, NUT-09, NUT-10, NUT-13, NUT-22`

---

This specification defines **Keyset V4**, identified by version byte `03`. It extends Cashu's [v3 BLS12-381 + Nutroot][00] protocol with hybrid post-quantum blind signatures.

Every v4 proof carries two blind signatures bound to the same keyset ID, amount, and secret. The classical half is the [BLS12-381 blind signature](00.md#pairing-based-bls-blind-signatures) `C`. The post-quantum half follows [PoMFRIT](https://eprint.iacr.org/2026/109), pairing NIST Round 3 [UOV](https://www.uovsig.org) signatures with [FAEST](https://faest.info) zero-knowledge proofs over `Keccak-p[800, 12]`. Both halves **MUST** verify on issuance, receive, and spend, so forging ecash requires breaking both BLS12-381 and UOV/FAEST.

## How It Works

In classical Cashu, blinding works through curve algebra. `Alice` multiplies her secret point by `r`, `Bob` signs it, and `Alice` divides `r` back out. Post-quantum signatures like UOV do not have that cancel-out trick, so Cashu uses a single-round-trip commit, sign, and prove flow alongside BLS12-381.

First, `Alice` commits to her secret `x` using a random 32-byte value `r_pq` and `Keccak-p[800, 12]`. She sends the resulting 32-byte commitment `B_pq` to `Bob` alongside `B_`. To `Bob`, `B_pq` looks like random bytes.

Next, `Bob` hashes `B_pq`, `keyset_id`, and `amount` with `Keccak-p[800, 12]` into a 45-byte signing target `t`. He derives a deterministic UOV preimage `s` on `t` and returns the 119-byte raw blind signature `C_pq_` alongside `C_`.

Later, `Alice` cannot reveal `C_pq_` or `B_pq` when sending or spending because `Bob` saw them during signing and could link issuance to spend. Instead, `Alice` keeps `r_pq`, `B_pq`, and `s` secret and builds a [VOLE-in-the-Head](https://eprint.iacr.org/2023/996) zero-knowledge proof. That proof convinces `Carol` and `Bob` that `Alice` holds a valid mint signature on `B_pq` for the claimed keyset ID, amount, and secret.

Multiple v4 notes can be proved together inside one aggregated FAEST-EM-128s v3 proof, up to 16 notes per batch. One proof costs `2,696 + 6,413 * k` bytes for `k` notes, starting at `9,109` bytes for a single note and `15,522` bytes for two notes. A reference C++23 and C ABI implementation lives in the Cashu fork of Cloudflare Research's [`vole-mole`](https://github.com/a1denvalu3/vole-mole/tree/cashu-nut-xx).

## Cipher Suites

Every v4 keyset commits to a `cipher_suite` string inside its [Keyset ID V4](02.md#keyset-id-v4).

| `cipher_suite`                      | Requirement  | Classical Half  | Post-Quantum Half                                                                                                                                   | PQ Key Size | Raw `C_pq_` | Proof Size (`1 <= k <= 16`) |
| ----------------------------------- | ------------ | --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | :---------: | :---------: | :-------------------------: |
| `HYBRID_BLS12_381_POMFRIT_UOV_128S` | **REQUIRED** | BLS12-381 BDHKE | [PoMFRIT](https://eprint.iacr.org/2026/109) + NIST R3 [UOV](https://www.uovsig.org) `ov-Ip-pkc` + [FAEST-EM-128s](https://eprint.iacr.org/2023/996) | `46,591 B`  |   `119 B`   |    `2,696 + 6,413 * k` B    |

Wallets **MUST** reject any v4 keyset advertising an unknown `cipher_suite` with error `12004` from [Error Codes][errors].

Unlike BLS12-381, which uses one public key `K_amount` per denomination, a v4 keyset holds a single keyset-level post-quantum keypair `(pk_pq, sk_pq)` shared across all denominations. Hashing `id_bytes` and `amount` into the signed target `t` locks each signature to its exact keyset, unit, and value.

## Keyset Discovery and Key Exchange

NUT-XX introduces no new HTTP endpoints.

The [NUT-06][06] `GET /v1/info` response signals that a mint offers v4 post-quantum keysets under `"nuts"`. The [NUT-02][02] `GET /v1/keysets` and [NUT-22][22] `GET /v1/auth/blind/keysets` responses keep metadata lightweight by adding `"cipher_suite"` and `"pq_key_hash"` to each v4 entry, where `"pq_key_hash"` is the lowercase hex `SHA256` of the raw public key bytes.

The [NUT-01][01] `GET /v1/keys`, [NUT-02][02] `GET /v1/keys/{keyset_id}`, and [NUT-22][22] `GET /v1/auth/blind/keys` endpoints return `"cipher_suite"` and `"pq_key"` directly inside each v4 `GetKeysResponse` entry, encoded with unpadded base64url.

When loading a v4 keyset, a wallet **MUST** decode `pq_key` to `46,591` bytes, confirm its `SHA256` matches `pq_key_hash` if known, recompute [`derive_keyset_id_v4`](02.md#keyset-id-v4) to verify it equals `id`, and cache the decoded key locally by `id`.

## Functions

Every function used in the protocol below is listed here, with cryptographic internals defined in the linked specifications and implemented in [`a1denvalu3/vole-mole`](https://github.com/a1denvalu3/vole-mole/tree/cashu-nut-xx).

| Function                                     | Definition                                                                                                                                                                                                |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `u64_BE(n)`                                  | Unsigned 8-byte big-endian integer encoding.                                                                                                                                                              |
| `zeros(n)`                                   | A byte string of `n` zero bytes (`0x00`).                                                                                                                                                                 |
| `base64url_encode(b)`, `base64url_decode(s)` | Unpadded URL-safe Base64 per [RFC 4648 Section 5](https://www.rfc-editor.org/rfc/rfc4648#section-5).                                                                                                      |
| `SHA256(data)`                               | 32-byte SHA-256 digest per [NIST FIPS 180-4](https://doi.org/10.6028/NIST.FIPS.180-4).                                                                                                                    |
| `keccak_p800(state)`                         | 12-round `Keccak-p[800, 12]` permutation over a 100-byte state per [NIST FIPS 202](https://doi.org/10.6028/NIST.FIPS.202).                                                                                |
| `hash_to_curve_G1(x)`, `e(P, Q)`             | BLS12-381 hash-to-curve and pairing defined in [NUT-00](00.md#pairing-based-bls-blind-signatures).                                                                                                        |
| `uov_sign(sk_pq, t)`                         | Deterministic NIST Round 3 `ov-Ip-pkc` preimage derivation (`ov_derive_preimage`) on 45-byte `t`, returning a 119-byte preimage `s` per [uovsig.org](https://www.uovsig.org).                             |
| `uov_verify(pk_pq, s, t)`                    | NIST Round 3 `ov-Ip-pkc` verification checking whether the 46,591-byte public map evaluated at 119-byte `s` equals 45-byte `t` per [uovsig.org](https://www.uovsig.org).                                  |
| `pomfrit_prove(items)`                       | Builds one [FAEST-EM-128s v3](https://eprint.iacr.org/2023/996) VOLE-in-the-Head proof over `1 <= k <= 16` ordered notes via [`cashu::prove`](https://github.com/a1denvalu3/vole-mole/tree/cashu-nut-xx). |
| `pomfrit_verify(public_items, pq_proof)`     | Verifies a single-note or aggregated proof against the matching ordered list of public inputs via [`cashu::verify`](https://github.com/a1denvalu3/vole-mole/tree/cashu-nut-xx).                           |

Each entry passed to `pomfrit_prove` is a tuple `(pk_pq, id_bytes, amount, x, r_pq, s)`. Each matching entry passed to `pomfrit_verify` is the public tuple `(pk_pq, id_bytes, amount, x)`. For every note in the batch, the QuickSilver relation proves all three equations below, and the Fiat-Shamir transcript absorbs the entire ordered `public_items` list.

```text
B_pq = keccak_p800(CASHU_COM_DST || r_pq || x || zeros(28))[0:32]
t    = keccak_p800(CASHU_TAG_DST || B_pq || id_bytes || u64_BE(amount) || zeros(20))[0:45]
uov_verify(pk_pq, s, t) == true
```

## Protocol

A v4 output starts from four values. The secret `x` is the 33-byte decoded [Nutroot secret](00.md#secret-bytes). The keyset ID `id_bytes` is the 33-byte decoded v4 ID starting with `0x03`. The classical blinding factor `r` comes from [NUT-13][13] type `0x01`, and the independent 32-byte blinding value `r_pq` comes from [NUT-13](13.md#v4-pq-blinding-factor) type `0x04`.

Both `Keccak-p[800, 12]` calls use 7-byte domain separation tags matching the `vole-mole` convention of a 4-byte protocol tag, 1-byte version `0x00`, purpose byte, and index byte:

```text
CASHU_COM_DST = b"cash\x00c0"   # hex: 63617368006330
CASHU_TAG_DST = b"cash\x00t0"   # hex: 63617368007430
```

### 1. Blinding

`Alice` computes both blinded values without needing `amount` or `pk_pq`. Putting `r_pq` and `x` into a single 100-byte state requires just one `Keccak-p[800, 12]` evaluation.

```text
Y    = hash_to_curve_G1(x)
B_   = r * Y
B_pq = keccak_p800(CASHU_COM_DST || r_pq || x || zeros(28))[0:32]
```

`Alice` sends a `BlindedMessage` with a 96-character lowercase hex string for `B_` and a 64-character lowercase hex string for `B_pq`. For [NUT-08][08] blank outputs, she sets `amount` to `0`.

```json
{
  "amount": <int>,
  "id": <66-char hex starting with "03">,
  "B_": <96-char hex>,
  "B_pq": <64-char hex>
}
```

### 2. Blind Signing

After validating the request and confirming that neither `B_` nor `B_pq` was signed before, `Bob` signs both halves atomically. Because `uov_sign` derives the UOV vinegar vector deterministically from `sk_pq` and `t`, [NUT-19][19] retries always produce the exact same `C_pq_`.

```text
C_    = a_amount * B_
t     = keccak_p800(CASHU_TAG_DST || B_pq || id_bytes || u64_BE(amount) || zeros(20))[0:45]
s     = uov_sign(sk_pq, t)
C_pq_ = s
```

`Bob` stores `(id, B_, B_pq) -> (amount, C_, C_pq_)` for [NUT-09][09] restore and returns a `BlindSignature` with no `dleq` field.

```json
{
  "amount": <int>,
  "id": <66-char hex starting with "03">,
  "C_": <96-char hex>,
  "C_pq_": <238-char hex>
}
```

### 3. Unblinding and Proving

When `Alice` receives a `BlindSignature`, she **MUST** verify both halves immediately and reject the response if either check fails.

```text
C = r^-1 * C_
verify e(C, g2) == e(hash_to_curve_G1(x), K_amount)

s = C_pq_
t = keccak_p800(CASHU_TAG_DST || B_pq || id_bytes || u64_BE(amount) || zeros(20))[0:45]
verify uov_verify(pk_pq, s, t) == true
```

While a coin sits in her wallet, `Alice` **MAY** store `(id, amount, secret, C, r_pq, C_pq_)` locally, which takes about 275 bytes per note. When sending a token or spending notes, she calls `pomfrit_prove` over up to 16 selected v4 notes at once to build a single aggregated proof, or over one note when a standalone `C_pq` is needed.

```text
pq_proof = pomfrit_prove([
  (pk_pq_0, id_bytes_0, amount_0, x_0, r_pq_0, s_0),
  ...
])
```

Wallets **MUST NOT** include `dleq` in a v4 `Proof` and **MUST NEVER** reveal `r`, `r_pq`, `B_pq`, or `C_pq_` to `Carol` or `Bob`.

### 4. Aggregated Proofs in Tokens and Spends

A v4 note is always authenticated by either its own single-note proof `C_pq` or an aggregated proof covering between 1 and 16 notes, never both.

In a [NUT-00 `TokenV4`](00.md#v4-tokens) string, `Alice` omits `"cpq"` from her v4 proofs and places one aggregated proof in the top-level `"pq"` byte field. That `"pq"` field covers every v4 proof in the token that omits `"cpq"`, ordered as they appear in `t` and then within each `p` array. A single `TokenV4` `"pq"` field **MUST** cover at most 16 v4 proofs; larger tokens either attach per-proof `"cpq"` values to excess notes or split across tokens. If every v4 proof carries `"cpq"`, `"pq"` is omitted.

In [NUT-03][03] `PostSwapRequest` and [NUT-05][05] `PostMeltRequest`, aggregated proofs travel in an optional top-level `"pq_proofs"` array. Each entry names between 1 and 16 distinct 0-based `inputs` positions covered by its `proof`, in the order passed to `pomfrit_prove`.

```json
{
  "inputs": [ ... ],
  "outputs": [ ... ],
  "pq_proofs": [
    {
      "indices": [0, 1, 2],
      "proof": "<hex>"
    }
  ]
}
```

Using an array lets `Alice` split spends larger than 16 notes across multiple batches, and lets `Carol` forward two received `cashuB` tokens inside a single swap by listing both aggregated proofs side by side. Every v4 input **MUST** either carry `Proof.C_pq` or appear in exactly one `pq_proofs` entry. Non-v4 inputs **MUST NOT** appear in `pq_proofs`.

In [NUT-22][22], each `authB` header carries a single blind authentication token, so it places a 1-note proof directly in `"cpq"`.

### 5. Public Verification

Any verifier holding the keyset's `K_amount` keys and `pk_pq` checks every v4 note on both halves.

For the classical half, the verifier checks the BLS12-381 pairing equation individually or via [NUT-00 batch verification](00.md#optional-batch-verification), rejecting with error `10001` on failure.

```text
verify e(C, g2) == e(hash_to_curve_G1(x), K_amount)
```

For the post-quantum half, the verifier calls `pomfrit_verify` once for each aggregated proof over its ordered notes, and once for each standalone `C_pq` as a 1-item list. Any failure or batch exceeding 16 notes **MUST** reject the token or transaction with error `10002`.

```text
verify pomfrit_verify(
  [(pk_pq_0, id_bytes_0, amount_0, x_0), ...],
  pq_proof
) == true
```

## Transaction Transcript and Nutroot Integration

V4 keysets follow all [v3 Nutroot transaction rules](00.md#04---transactions-v3-keysets) with two extra [NUT-00 TLV](00.md#the-transaction-transcript) fields.

In a proof input record `0x11`, field `05` is the 32-byte `SHA256` of the decoded post-quantum proof bytes authenticating that input. That is `SHA256(C_pq)` for a standalone proof, or `SHA256(pq_proofs[m].proof)` when the input is covered by an aggregated proof. Field `05` **MUST** be present if and only if the input uses a v4 keyset.

In a blinded message output record `0x21`, field `04` is the 32-byte raw `B_pq` value. Field `04` **MUST** be present if and only if the output uses a v4 keyset.

Transactions **MUST NOT** repeat `B_pq` across outputs, and mints **MUST** reject a previously-seen `B_pq` on non-restore requests with error `10003`. Mints **MUST** accept transactions that mix v3 and v4 elements, as well as pre-v3 inputs swapping into v4 outputs.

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

**Reference Implementation (`vole-mole` Cashu fork):** [`a1denvalu3/vole-mole` (`cashu-nut-xx`)](https://github.com/a1denvalu3/vole-mole/tree/cashu-nut-xx), forked from Cloudflare Research's [`cloudflareresearch/vole-mole`](https://github.com/cloudflareresearch/vole-mole), providing the `vole_mole::cashu` C++23 API, `cashu_c.h` C ABI, and test vector generator.

**PoMFRIT:** C. Baum, M. Beckmann, W. Beullens, S. Mukherjee, C. Rechberger, _Concretely Efficient Blind Signatures Based on VOLE-in-the-Head Proofs and the MAYO Trapdoor_, [ePrint 2026/109](https://eprint.iacr.org/2026/109).

**UOV (`ov-Ip-pkc`, NIST Round 3):** A. Kipnis, J. Patarin, L. Goubin, _Unbalanced Oil and Vinegar Signature Schemes_ (EUROCRYPT 1999), [DOI 10.1007/3-540-48910-X_15](https://doi.org/10.1007/3-540-48910-X_15), and the NIST Round 3 specification at [uovsig.org](https://www.uovsig.org).

**FAEST / VOLE-in-the-Head:** C. Baum et al., _Publicly Verifiable Zero-Knowledge and Post-Quantum Signatures from VOLE-in-the-Head_ (CRYPTO 2023), [ePrint 2023/996](https://eprint.iacr.org/2023/996) and [faest.info](https://faest.info).

**Standards:** [NIST FIPS 202](https://doi.org/10.6028/NIST.FIPS.202) (`Keccak-p[800, 12]`), [NIST FIPS 180-4](https://doi.org/10.6028/NIST.FIPS.180-4) (SHA-256), and [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648) (Base64url).

**Note:** See the end-to-end verified [test vectors][tests].

[00]: 00.md
[01]: 01.md
[02]: 02.md
[03]: 03.md
[05]: 05.md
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
