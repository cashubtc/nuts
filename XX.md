# NUT-XX: Hybrid Post-Quantum Blind Signatures

`optional`

`depends on: NUT-00, NUT-01, NUT-02, NUT-04, NUT-20`

`uses: NUT-03, NUT-05, NUT-06, NUT-08, NUT-09, NUT-10, NUT-13, NUT-22`

---

This specification defines **Keyset V4**, identified by version byte `03`. It extends Cashu's [v3 BLS12-381 + Nutroot][00] protocol with hybrid post-quantum blind signatures.

Every v4 proof carries two blind signatures bound to the same keyset ID, amount, and secret. The classical half is the [BLS12-381 blind signature](00.md#pairing-based-bls-blind-signatures) `C`. The post-quantum half uses [PoMFRIT](https://eprint.iacr.org/2026/109) with [UOV](https://www.uovsig.org) signatures and [FAEST](https://faest.info) zero-knowledge proofs. Both halves **MUST** verify on issuance, receive, and spend, so forging ecash requires breaking both BLS12-381 and UOV/FAEST.

## How It Works

In classical Cashu, blinding works through curve algebra. `Alice` multiplies her secret point by `r`, `Bob` signs it, and `Alice` divides `r` back out. Post-quantum signatures like UOV do not have that cancel-out trick, so PoMFRIT uses a single-round-trip commit, sign, and prove flow alongside BLS12-381.

First, `Alice` commits to her secret `x` using a random 32-byte value `r_pq` and `SHAKE256`. She sends the resulting 48-byte commitment `B_pq` to `Bob` alongside `B_`. To `Bob`, `B_pq` looks like random bytes.

Next, `Bob` hashes `keyset_id`, `amount`, `B_pq`, and a 16-byte `salt` into a 44-byte digest `t`. He signs `t` with plain UOV and returns the 128-byte raw signature `C_pq_` alongside `C_`.

Later, `Alice` cannot reveal `C_pq_` or `B_pq` when sending or spending because `Bob` saw them during signing and could link issuance to spend. Instead, `Alice` keeps `r_pq`, `salt`, and `s` secret and builds a compact [VOLE-in-the-Head](https://eprint.iacr.org/2023/996) zero-knowledge proof. That proof convinces `Carol` and `Bob` that `Alice` holds a valid mint signature on `B_pq` for the claimed keyset ID, amount, and secret.

Multiple v4 notes can be proved together inside a single aggregated FAEST proof. One proof carries about `2.2 KB` of fixed tree overhead plus `2.1 KB` per note, cutting multi-note tokens and spends by roughly 35% to 46% compared to separate per-note proofs.

## Cipher Suites

Every v4 keyset commits to a `cipher_suite` string inside its [Keyset ID V4](02.md#keyset-id-v4).

| `cipher_suite`                      | Requirement  | Classical Half  | Post-Quantum Half                                                                                                                   | PQ Key Size | Raw `C_pq_` | Proof Size (`k` notes) |
| ----------------------------------- | ------------ | --------------- | ----------------------------------------------------------------------------------------------------------------------------------- | :---------: | :---------: | :--------------------: |
| `HYBRID_BLS12_381_POMFRIT_UOV_128S` | **REQUIRED** | BLS12-381 BDHKE | [PoMFRIT](https://eprint.iacr.org/2026/109) + [UOV](https://www.uovsig.org) `ov-Ip-pkc` + [FAEST](https://eprint.iacr.org/2023/996) | `43,576 B`  |   `128 B`   |  `~2.2 + 2.1 * k` KB   |

Wallets **MUST** reject any v4 keyset advertising an unknown `cipher_suite` with error `12004` from [Error Codes][errors].

Unlike BLS12-381, which uses one public key `K_amount` per denomination, a v4 keyset holds a single keyset-level post-quantum keypair `(pk_pq, sk_pq)` shared across all denominations. Hashing `id_bytes` and `amount` into the signed digest `t` locks each signature to its exact keyset, unit, and value.

## Keyset Discovery and Key Exchange

NUT-XX introduces no new HTTP endpoints.

The [NUT-06][06] `GET /v1/info` response signals that a mint offers v4 post-quantum keysets under `"nuts"`. The [NUT-02][02] `GET /v1/keysets` and [NUT-22][22] `GET /v1/auth/blind/keysets` responses keep metadata lightweight by adding `"cipher_suite"` and `"pq_key_hash"` to each v4 entry, where `"pq_key_hash"` is the lowercase hex `SHA256` of the raw public key bytes.

The [NUT-01][01] `GET /v1/keys`, [NUT-02][02] `GET /v1/keys/{keyset_id}`, and [NUT-22][22] `GET /v1/auth/blind/keys` endpoints return `"cipher_suite"` and `"pq_key"` directly inside each v4 `GetKeysResponse` entry, encoded with unpadded base64url.

When loading a v4 keyset, a wallet **MUST** decode `pq_key` to `43,576` bytes, confirm its `SHA256` matches `pq_key_hash` if known, recompute [`derive_keyset_id_v4`](02.md#keyset-id-v4) to verify it equals `id`, and cache the decoded key locally by `id`.

## Functions

Every function used in the protocol below is listed here, with cryptographic internals defined in the linked specifications.

| Function                                     | Definition                                                                                                                                             |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `u32_BE(n)`, `u64_BE(n)`                     | Unsigned 4-byte and 8-byte big-endian integer encodings.                                                                                               |
| `hex_encode(b)`, `hex_decode(s)`             | Lowercase hexadecimal encoding and decoding.                                                                                                           |
| `base64url_encode(b)`, `base64url_decode(s)` | Unpadded URL-safe Base64 per [RFC 4648 Section 5](https://www.rfc-editor.org/rfc/rfc4648#section-5).                                                   |
| `SHA256(data)`                               | 32-byte SHA-256 digest per [NIST FIPS 180-4](https://doi.org/10.6028/NIST.FIPS.180-4).                                                                 |
| `HMAC_SHA256(key, msg)`                      | 32-byte HMAC-SHA256 tag per [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104).                                                                        |
| `SHAKE256(data, L)`                          | `L`-byte SHAKE256 output per [NIST FIPS 202](https://doi.org/10.6028/NIST.FIPS.202).                                                                   |
| `hash_to_curve_G1(x)`, `e(P, Q)`             | BLS12-381 hash-to-curve and pairing defined in [NUT-00](00.md#pairing-based-bls-blind-signatures).                                                     |
| `uov_sign(sk_pq, t, salt)`                   | `ov-Ip-pkc` signing on 44-byte `t` and 16-byte `salt`, returning a 112-byte signature `s` or `FAIL` per [uovsig.org](https://www.uovsig.org).          |
| `uov_verify(pk_pq, s, t)`                    | `ov-Ip-pkc` verification checking 112-byte `s` against 44-byte `t` under 43,576-byte `pk_pq` per [uovsig.org](https://www.uovsig.org).                 |
| `pomfrit_prove(items)`                       | Builds one [PoMFRIT](https://eprint.iacr.org/2026/109) [FAEST-EM-128s](https://eprint.iacr.org/2023/996) proof over an ordered list of `k >= 1` notes. |
| `pomfrit_verify(public_items, pq_proof)`     | Verifies an aggregated or single-note proof against the matching ordered list of public inputs per [PoMFRIT](https://eprint.iacr.org/2026/109).        |

Each entry passed to `pomfrit_prove` is a tuple `(pk_pq, id_bytes, amount, x, r_pq, salt, s)`. Each matching entry passed to `pomfrit_verify` is the public tuple `(pk_pq, id_bytes, amount, x)`. For every entry in the list, the zero-knowledge circuit proves all three equations below, and the Fiat-Shamir transcript absorbs the entire ordered `public_items` list. See [`vole-mole`](https://github.com/cloudflareresearch/vole-mole) for a reference implementation.

```text
B_pq = SHAKE256(PQ_COM_DST || x || r_pq, 48)
t    = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 44)
uov_verify(pk_pq, s, t) == true
```

## Protocol

A v4 output starts from four values. The secret `x` is the 33-byte decoded [Nutroot secret](00.md#secret-bytes). The keyset ID `id_bytes` is the 33-byte decoded v4 ID starting with `0x03`. The classical blinding factor `r` comes from [NUT-13][13] type `0x01`, and the independent 32-byte blinding value `r_pq` comes from [NUT-13](13.md#v4-pq-blinding-factor) type `0x04`.

All hashes use raw ASCII domain tags with no trailing null byte:

```text
PQ_COM_DST  = b"Cashu_PQ_Com_v1"
PQ_SIGN_DST = b"Cashu_PQ_Sign_v1"
PQ_SALT_DST = b"Cashu_PQ_Salt_v1"
```

### 1. Blinding

`Alice` computes both blinded values without needing `amount` or `pk_pq`. Because `PQ_COM_DST || x || r_pq` is 80 bytes, `B_pq` always fits inside a single 136-byte SHAKE256 block.

```text
Y    = hash_to_curve_G1(x)
B_   = r * Y
B_pq = SHAKE256(PQ_COM_DST || x || r_pq, 48)
```

`Alice` sends a `BlindedMessage` with 96-character lowercase hex strings for `B_` and `B_pq`. For [NUT-08][08] blank outputs, she sets `amount` to `0`.

```json
{
  "amount": <int>,
  "id": <66-char hex starting with "03">,
  "B_": <96-char hex>,
  "B_pq": <96-char hex>
}
```

### 2. Blind Signing

After validating the request and confirming that neither `B_` nor `B_pq` was signed before, `Bob` signs both halves atomically. For the UOV half, `Bob` iterates a counter `ctr` from `0` upward until `uov_sign` succeeds. Deriving `salt` deterministically ensures [NUT-19][19] retries always produce the same signature. The preimage of `t` is 121 bytes, which again fits in one SHAKE256 block.

```text
C_    = a_amount * B_
salt  = HMAC_SHA256(sk_pq, PQ_SALT_DST || id_bytes || u64_BE(amount) || B_pq || u32_BE(ctr))[:16]
t     = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 44)
s     = uov_sign(sk_pq, t, salt)
C_pq_ = s || salt
```

`Bob` stores `(id, B_, B_pq) -> (amount, C_, C_pq_)` for [NUT-09][09] restore and returns a `BlindSignature` with no `dleq` field.

```json
{
  "amount": <int>,
  "id": <66-char hex starting with "03">,
  "C_": <96-char hex>,
  "C_pq_": <256-char hex>
}
```

### 3. Unblinding and Proving

When `Alice` receives a `BlindSignature`, she **MUST** verify both halves immediately and reject the response if either check fails.

```text
C = r^-1 * C_
verify e(C, g2) == e(hash_to_curve_G1(x), K_amount)

s    = C_pq_[0:112]
salt = C_pq_[112:128]
t    = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 44)
verify uov_verify(pk_pq, s, t) == true
```

While a coin sits in her wallet, `Alice` **MAY** store `(id, amount, secret, C, r_pq, C_pq_)` locally, which takes about 290 bytes per note. When sending a token or spending notes, she calls `pomfrit_prove` over all selected v4 notes at once to produce a single aggregated proof, or over a single note when an individual `C_pq` is needed.

```text
pq_proof = pomfrit_prove([
  (pk_pq_0, id_bytes_0, amount_0, x_0, r_pq_0, salt_0, s_0),
  ...
])
```

Wallets **MUST NOT** include `dleq` in a v4 `Proof` and **MUST NEVER** reveal `r`, `r_pq`, `salt`, or `s` to `Carol` or `Bob`.

### 4. Aggregated Proofs in Tokens and Spends

A v4 note is always authenticated by either its own single-note proof `C_pq` or an aggregated proof covering a batch of notes, never both.

In a [NUT-00 `TokenV4`](00.md#v4-tokens) string, `Alice` omits `"cpq"` from her v4 proofs and places one aggregated proof in the top-level `"pq"` byte field. That `"pq"` field covers every v4 proof in the token that omits `"cpq"`, ordered as they appear in `t` and then within each `p` array. If a token carries per-proof `"cpq"` values instead, `"pq"` is omitted when no v4 proof lacks `"cpq"`.

In [NUT-03][03] `PostSwapRequest` and [NUT-05][05] `PostMeltRequest`, aggregated proofs travel in an optional top-level `"pq_proofs"` array. Each entry names the exact 0-based `inputs` positions covered by its `proof`, in the order passed to `pomfrit_prove`.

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

Using an array allows `Alice` to send one entry covering all of her own inputs, while also letting `Carol` forward two received `cashuB` tokens inside a single swap by listing both aggregated proofs side by side. Every v4 input **MUST** either carry `Proof.C_pq` or appear in exactly one `pq_proofs` entry. Non-v4 inputs **MUST NOT** appear in `pq_proofs`.

In [NUT-22][22], each `authB` header carries a single blind authentication token, so it places a 1-note proof directly in `"cpq"`.

### 5. Public Verification

Any verifier holding the keyset's `K_amount` keys and `pk_pq` checks every v4 note on both halves.

For the classical half, the verifier checks the BLS12-381 pairing equation individually or via [NUT-00 batch verification](00.md#optional-batch-verification), rejecting with error `10001` on failure.

```text
verify e(C, g2) == e(hash_to_curve_G1(x), K_amount)
```

For the post-quantum half, the verifier calls `pomfrit_verify` once for each aggregated proof over its ordered notes, and once for each standalone `C_pq` as a 1-item list. Any failure **MUST** reject the token or transaction with error `10002`.

```text
verify pomfrit_verify(
  [(pk_pq_0, id_bytes_0, amount_0, x_0), ...],
  pq_proof
) == true
```

## Transaction Transcript and Nutroot Integration

V4 keysets follow all [v3 Nutroot transaction rules](00.md#04---transactions-v3-keysets) with two extra [NUT-00 TLV](00.md#the-transaction-transcript) fields.

In a proof input record `0x11`, field `05` is the 32-byte `SHA256` of the decoded post-quantum proof bytes authenticating that input. That is `SHA256(C_pq)` for a standalone proof, or `SHA256(pq_proofs[m].proof)` when the input is covered by an aggregated proof. Field `05` **MUST** be present if and only if the input uses a v4 keyset.

In a blinded message output record `0x21`, field `04` is the 48-byte raw `B_pq` value. Field `04` **MUST** be present if and only if the output uses a v4 keyset.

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

- **PoMFRIT:** C. Baum, M. Beckmann, W. Beullens, S. Mukherjee, C. Rechberger, _Concretely Efficient Blind Signatures Based on VOLE-in-the-Head Proofs and the MAYO Trapdoor_ — [ePrint 2026/109](https://eprint.iacr.org/2026/109), and Cloudflare Research [`vole-mole`](https://github.com/cloudflareresearch/vole-mole)
- **UOV (`ov-Ip-pkc`):** A. Kipnis, J. Patarin, L. Goubin, _Unbalanced Oil and Vinegar Signature Schemes_ (EUROCRYPT 1999) — [DOI 10.1007/3-540-48910-X_15](https://doi.org/10.1007/3-540-48910-X_15), [uovsig.org](https://www.uovsig.org)
- **FAEST / VOLE-in-the-Head:** C. Baum et al., _Publicly Verifiable Zero-Knowledge and Post-Quantum Signatures from VOLE-in-the-Head_ (CRYPTO 2023) — [ePrint 2023/996](https://eprint.iacr.org/2023/996), [faest.info](https://faest.info)
- **Standards:** [NIST FIPS 202](https://doi.org/10.6028/NIST.FIPS.202) (SHAKE256), [NIST FIPS 180-4](https://doi.org/10.6028/NIST.FIPS.180-4) (SHA-256), [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) (HMAC), [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648) (Base64url)

**Note:** See the [test vectors][tests].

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
