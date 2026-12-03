# NUT-XX: Hybrid Post-Quantum Blind Signatures

`optional`

`depends on: NUT-00, NUT-01, NUT-02, NUT-04, NUT-20`

`uses: NUT-06, NUT-08, NUT-09, NUT-10, NUT-13, NUT-22`

---

This specification defines **Keyset V4 (version byte `03`)**, extending Cashu's [v3 BLS12-381 + Nutroot][00] protocol with **hybrid post-quantum blind signatures**.

A v4 proof carries two blind signatures bound to the same `(keyset_id, amount, secret)`:

1. The classical [BLS12-381 blind signature](00.md#pairing-based-bls-blind-signatures) (`C`).
2. A publicly verifiable post-quantum blind signature (`C_pq`) based on [PoMFRIT](https://eprint.iacr.org/2026/109) (a blind signature built from [UOV](https://www.uovsig.org) or [MAYO](https://pqmayo.org) signatures and [FAEST](https://faest.info) zero-knowledge proofs).

Both signatures **MUST** verify when tokens are issued, received, and spent:

- **Hybrid security (unforgeability):** To forge ecash, an attacker must break **both** BLS12-381 **and** the keyset's post-quantum scheme. Even if a future quantum computer breaks BLS12-381, mints stay safe. Even if a flaw is later found in the post-quantum scheme, mints remain at least as safe as classical BLS12-381.
- **Post-quantum privacy (blindness):** BLS12-381 blinding (`B_ = r * Y`) already hides `x` against any quantum attacker. The post-quantum side hides `x` inside a [SHAKE256](https://doi.org/10.6028/NIST.FIPS.202) hash commitment (`B_pq`) using an independent random 32-byte value (`r_pq`), so a mint recording old traffic cannot link past blinded outputs to tokens spent later.
- **Same 1-round-trip flow:** Like existing Cashu, `Alice` sends one request and `Bob` sends one response, with no retries and no server session state. Minting ([NUT-04][04]), swapping ([NUT-03][03]), melting ([NUT-05][05]), blank change outputs ([NUT-08][08]), wallet recovery ([NUT-09][09], [NUT-13][13]), response caching ([NUT-19][19]), and Nutroot transactions ([NUT-00](00.md#the-transaction-transcript)) all work without extra round-trips.

## Cipher Suites

Every v4 keyset commits to a `cipher_suite` string in its [Keyset ID V4](02.md#keyset-id-v4), making it straightforward to add or rotate post-quantum schemes in the future.

| `cipher_suite`                        | Requirement            | Classical Half  | Post-Quantum Half                                                                                                                                                   |        PQ Key Size         | Raw `C_pq_` Size | Proof `C_pq` Size |
| ------------------------------------- | ---------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------: | :--------------: | :---------------: |
| `HYBRID_BLS12_381_POMFRIT_UOV_128S`   | **REQUIRED** (default) | BLS12-381 BDHKE | [PoMFRIT](https://eprint.iacr.org/2026/109) with [UOV](https://www.uovsig.org) (`ov-Ip-pkc`) + [FAEST](https://eprint.iacr.org/2023/996) (`FAEST-EM-128s`)          | `43,576 B` (or compressed) |     `128 B`      |     `~4.3 KB`     |
| `HYBRID_BLS12_381_POMFRIT_MAYO1_128S` | OPTIONAL               | BLS12-381 BDHKE | [PoMFRIT](https://eprint.iacr.org/2026/109) with [MAYO](https://eprint.iacr.org/2021/1144) (`MAYO-1`) + [FAEST](https://eprint.iacr.org/2023/996) (`FAEST-EM-128s`) | `1,420 B` (or compressed)  |     `454 B`      |     `~6.7 KB`     |

Implementations supporting NUT-XX **MUST** implement `HYBRID_BLS12_381_POMFRIT_UOV_128S` and **MAY** implement additional suites. Wallets **MUST** reject keysets advertising an unrecognized `cipher_suite` (see [Error Codes][errors] `12004`).

### One Post-Quantum Key per Keyset

Classical BLS12-381 uses one G2 public key `K_amount` for each denomination (`1, 2, 4, ...`). Rather than shipping 64 separate post-quantum public keys, a v4 keyset uses **one single post-quantum keypair `(pk_pq, sk_pq)`** shared across every denomination in that keyset.

To prevent a signature for one amount (such as `1`) from being reused for another amount (such as `8`), both `keyset_id` and `amount` are hashed into the value `Bob` signs and included as public inputs when anyone verifies `C_pq`.

For `HYBRID_BLS12_381_POMFRIT_UOV_128S`, `pk_pq` is the standard `ov-Ip-pkc` public key (`43,576 bytes`, as specified at [uovsig.org](https://www.uovsig.org)). Compressed key encodings **MAY** be used if they expand deterministically to the exact same `ov-Ip-pkc` verification key.

## Hybrid Protocol (`HYBRID_BLS12_381_POMFRIT_UOV_128S`)

### Notation and Constants

- `x`: the proof's decoded **33-byte** [Nutroot secret bytes](00.md#secret-bytes) (`bytes.fromhex(Proof.secret)`).
- `id_bytes`: the decoded **33-byte** [v4 keyset ID](02.md#keyset-id-v4) (leading byte `0x03`).
- `u64_BE(amount)`: `amount` encoded as an unsigned **8-byte big-endian** integer.
- `r`: classical BLS12-381 blinding scalar in `Fr*` ([NUT-13][13] type `0x01`).
- `r_pq`: post-quantum blinding value, **32 random bytes** ([NUT-13][13] type `0x04`). `r_pq` **MUST** be generated independently of `r` and `k`.
- `salt`: 16-byte UOV signing salt (`ov-Ip`).
- `SHAKE256(data, L)`: the [NIST FIPS 202](https://doi.org/10.6028/NIST.FIPS.202) SHAKE256 hash function returning `L` bytes.
- `uov_verify_eval(pk_pq, s)`: evaluates the `ov-Ip-pkc` public key map on a 112-byte signature vector `s`, producing a 44-byte output to compare against the target digest `t`.

Domain separation tags (raw ASCII bytes, no trailing null):

```text
PQ_COM_DST  = b"Cashu_PQ_Com_v1"   # 15 bytes
PQ_SIGN_DST = b"Cashu_PQ_Sign_v1"  # 16 bytes
PQ_SALT_DST = b"Cashu_PQ_Salt_v1"  # 16 bytes
```

### 1. Blinding (`Alice`)

`Alice` creates both blinded values from `(x, r, r_pq)` **without** needing `amount` or `pk_pq`:

1. **Classical BLS12-381:**
   ```text
   Y  = hash_to_curve_G1(x)      # 48 bytes
   B_ = r * Y                    # 48 bytes (96 lowercase hex chars)
   ```
2. **Post-Quantum Commitment:**
   ```text
   B_pq = SHAKE256(PQ_COM_DST || x || r_pq, 48)   # 48 bytes (96 lowercase hex chars)
   ```
   Because `PQ_COM_DST (15 B) || x (33 B) || r_pq (32 B)` is **80 bytes** (smaller than SHAKE256's 136-byte block size), hashing `B_pq` takes only a single SHAKE256 block inside the zero-knowledge proof, regardless of what spending conditions `x` commits to.

`Alice` sends `BlindedMessage`:

```json
{
  "amount": <int>,
  "id": <66-char lowercase hex starting with "03">,
  "B_": <96-char lowercase hex>,
  "B_pq": <96-char lowercase hex>
}
```

For [NUT-08][08] blank outputs, `Alice` sets `"amount": 0`; `B_` and `B_pq` are computed the same way, and `Bob` fills in the actual `amount` before signing.

### 2. Blind Signing (`Bob`)

After checking the request (active v4 keyset, valid inputs or quote, balanced amounts, valid Nutroot witnesses, and `(B_, B_pq)` never signed before), `Bob` signs both halves together:

1. **Classical BLS12-381:**
   ```text
   C_ = a_amount * B_            # 48 bytes (96 lowercase hex chars)
   ```
2. **Post-Quantum UOV (`ov-Ip-pkc`):**
   - `Bob` picks a 16-byte `salt`. Mints **SHOULD** derive `salt` deterministically with a retry counter (`ctr = 0, 1, ...`) so retries under [NUT-19][19] always return the same signature:
     ```text
     salt = HMAC_SHA256(sk_pq, PQ_SALT_DST || id_bytes || u64_BE(amount) || B_pq || u32_BE(ctr))[:16]
     ```
   - `Bob` hashes the keyset ID, amount, commitment, and salt into a **44-byte signing target `t`**:
     ```text
     t = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 44)
     ```
     This input is **121 bytes** (`16 + 33 + 8 + 48 + 16`), which again fits in a single 136-byte SHAKE256 block.
   - `Bob` uses `sk_pq` to compute a **112-byte UOV signature `s`** such that `uov_verify_eval(pk_pq, s) == t` (if UOV signing hits a rare uninvertible matrix, `Bob` increments `ctr` and tries again).
   - `Bob` concatenates `C_pq_ = s || salt` (`128 bytes` / `256` lowercase hex chars).

`Bob` stores `(id, B_, B_pq) -> (amount, C_, C_pq_)` for [NUT-09][09] restore and returns `BlindSignature`:

```json
{
  "amount": <int>,
  "id": <66-char lowercase hex starting with "03">,
  "C_": <96-char lowercase hex>,
  "C_pq_": <256-char lowercase hex>
}
```

Mints **MUST NOT** include `dleq` in a v4 `BlindSignature`, and wallets **MUST NOT** include `dleq` in a v4 `Proof`.

### 3. Issuance Verification and Unblinding (`Alice`)

When `Alice` receives `BlindSignature`, she **MUST** verify both halves immediately before saving the coin:

1. **Classical unblinding and pairing check:**
   ```text
   C = r^-1 * C_
   verify e(C, g2) == e(hash_to_curve_G1(x), K_amount)
   ```
2. **Post-quantum signature check:**
   - Split `C_pq_` into `s = C_pq_[:112]` and `salt = C_pq_[112:128]`.
   - Recompute `t = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 44)`.
   - Verify `uov_verify_eval(pk_pq, s) == t` using the keyset's verified `pk_pq`. If this check fails, `Alice` **MUST** reject the signature.

**Compact wallet storage & lazy proving:** While a coin sits in `Alice`'s wallet, she **MAY** store `(id, amount, secret, C, r_pq, C_pq_)` (`~290 bytes` per coin) and only build the larger `C_pq` proof right before sending or spending it.

**Building `C_pq` (`PoMFRIT.Prove`):** Because `Bob` saw `B_pq`, `salt`, and `s` during signing, `Alice` cannot hand `C_pq_` directly to `Carol` or `Bob` without breaking unlinkability. Instead, `Alice` creates a non-interactive zero-knowledge proof `C_pq` (`~4.3 KB`) using [PoMFRIT](https://eprint.iacr.org/2026/109) ([FAEST-EM-128s](https://eprint.iacr.org/2023/996) VOLE-in-the-Head; see Cloudflare's reference implementation [`vole-mole`](https://github.com/cloudflareresearch/vole-mole)):

- **Public inputs (known to any verifier):** `(pk_pq, id_bytes, u64_BE(amount), x)`
- **Private witness (kept secret by `Alice`):** `(r_pq, salt, s)`
- **Statement proved in zero knowledge:**
  1. `B_pq = SHAKE256(PQ_COM_DST || x || r_pq, 48)`
  2. `t = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 44)`
  3. `uov_verify_eval(pk_pq, s) == t`

The proof transcript **MUST** hash in `id_bytes || u64_BE(amount) || x` so `C_pq` cannot be copied onto a different keyset, amount, or secret.

### 4. Public Verification (`Carol` on Receive, `Bob` on Spend)

Anyone holding the v4 keyset's `K_amount` and `pk_pq` verifies a v4 `Proof` `(id, amount, secret, C, C_pq)` by checking **both**:

1. **Classical BLS12-381:** `e(C, g2) == e(hash_to_curve_G1(x), K_amount)` (individually or via [NUT-00 batch verification](00.md#optional-batch-verification)).
2. **Post-Quantum PoMFRIT:** `PoMFRIT.Verify(pk_pq, id_bytes, u64_BE(amount), x, C_pq) == true`.

If **either** check fails, the verifier **MUST** reject the proof (`Bob` returns error `10002` when the PQ check fails, or `10001` when the classical check fails; see [Error Codes][errors]).

`Alice` **NEVER** reveals `r`, `r_pq`, `salt`, or `s` to `Carol` or `Bob`.

### `HYBRID_BLS12_381_POMFRIT_MAYO1_128S` (Optional Suite)

Uses the exact same steps and domain tags as above, replacing `ov-Ip-pkc` with [MAYO-1](https://pqmayo.org) ([Beullens, ePrint 2021/1144](https://eprint.iacr.org/2021/1144)):

- `pk_pq`: `1,420 bytes`
- `C_pq_`: `454 bytes` (438-byte MAYO-1 signature + 16-byte `salt`)
- `t`: `32 bytes` (`SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 32)`)
- `C_pq`: `~6.7 KB`

## PQ Public Key Distribution Endpoint

To keep `GET /v1/keys` small, v4 keysets in `GET /v1/keys` and `GET /v1/keysets` include only `cipher_suite` and `pq_key_hash` (`SHA256(pq_key)`, 64 lowercase hex chars). The full `pq_key` is served from a separate cacheable endpoint:

**Request** of `Alice`:

```http
GET https://mint.host:3338/v1/keys/{keyset_id}/pq
```

With curl:

```bash
curl -X GET https://mint.host:3338/v1/keys/030cbda30f6aa98e27af4b299e4d93c14d398d643ab22cd47f74b172c6d0257d94/pq
```

If successful, `Bob` responds with `GetPqKeyResponse`:

```json
{
  "id": "030cbda30f6aa98e27af4b299e4d93c14d398d643ab22cd47f74b172c6d0257d94",
  "cipher_suite": "HYBRID_BLS12_381_POMFRIT_UOV_128S",
  "pq_key": "<base64url-encoded pq_key bytes>"
}
```

When the client sends `Accept: application/octet-stream`, `Bob` **MAY** return the raw `pq_key` bytes directly. Mints **SHOULD** set `Cache-Control: public, max-age=31536000, immutable`.

Wallets **MUST**:

1. Verify `SHA256(pq_key_bytes) == pq_key_hash` from the keyset metadata.
2. Recompute [Keyset ID V4](02.md#keyset-id-v4) from `(keys, unit, input_fee_ppk, cipher_suite, pq_key_hash)` and verify it equals `id`.
3. Cache `pq_key` permanently by `id` (it only needs to be downloaded once per keyset).

For [NUT-22][22] blind authentication keysets with version byte `03`, the corresponding endpoint is `GET /v1/auth/blind/keys/{keyset_id}/pq`.

## Transaction Transcript and Nutroot Integration

V4 keysets follow all [v3 Nutroot transaction rules](00.md#04---transactions-v3-keysets), with two extra TLV fields in [NUT-00](00.md#the-transaction-transcript):

- **Proof input (`0x11`):** field `05` = `SHA256(C_pq)` (32 bytes), present **if and only if** the proof uses a v4 (`03`) keyset.
- **Blinded message output (`0x21`):** field `04` = `B_pq` (48 bytes), present **if and only if** the output uses a v4 (`03`) keyset.

As with `B_`, a transaction **MUST NOT** contain duplicate `B_pq` values across its outputs, and a mint **MUST** reject any previously-seen `B_pq` on a non-restore request (error `10003`, or idempotent return via [NUT-09][09]). Mints **MUST** accept transactions that mix v3 (`02`) and v4 (`03`) inputs and outputs (or pre-v3 inputs to v4 outputs on `/v1/swap`), so users can upgrade old ecash to v4 in a single swap.

## Security Considerations

1. **What this NUT protects (and what comes next):** This NUT makes Cashu's **blind signatures** post-quantum safe, stopping a quantum attacker from forging ecash or linking past blinded issuance to spent proofs. User-side **spend locks** (`Proof.secret` `secp256k1` keys, BIP-340 Schnorr witnesses, [NUT-20][20] quote locks, and [NUT-28][28] P2BK) still use classical `secp256k1` in this specification. If a quantum attacker learns a proof's `secp256k1` public key `secret`, they could derive its private key and spend it via the key path (even bypassing a [NUT-10](10.md#the-internal-key) NUMS script tree). Wallets **SHOULD** keep bearer secrets private until spending; post-quantum spend witnesses and P2BK are left to a follow-up NUT.
2. **Independent blinding randomness:** Reusing `r` or deriving `r_pq` from `r` breaks independence between the two halves. Wallets **MUST** derive `r_pq` with [NUT-13](13.md#v4-pq-blinding-factor) type `0x04` (or a separate 32-byte CSPRNG draw).
3. **Request size limits:** Because each v4 `Proof.C_pq` is `~4.3 KB` (`~8.6 KB` hex in JSON), mints supporting NUT-XX **SHOULD** increase HTTP request body limits and tune [NUT-06][06] `max_array_length` accordingly, and allow HTTP headers of at least `16 KB` when using [NUT-22][22] `authB` tokens.

## Mint info setting

The [NUT-06][06] `nuts` object advertises supported cipher suites:

```json
"nuts": {
  "XX": {
    "supported_suites": [
      "HYBRID_BLS12_381_POMFRIT_UOV_128S"
    ],
    "preferred_suite": "HYBRID_BLS12_381_POMFRIT_UOV_128S"
  }
}
```

- `supported_suites`: non-empty list of cipher suite identifiers the mint supports for v4 keysets.
- `preferred_suite`: cipher suite identifier wallets **SHOULD** pick when multiple v4 suites are active.

## References

- **PoMFRIT (VOLE-in-the-Head blind signatures):** C. Baum, J. Beckmann, W. Beullens, P. Mukherjee, C. Rechberger, _Concretely Efficient Blind Signatures Based on VOLE-in-the-Head Proofs and the MAYO Trapdoor_ — [ePrint 2026/109](https://eprint.iacr.org/2026/109)
- **PoMFRIT-UOV reference implementation:** Cloudflare Research, [`vole-mole`](https://github.com/cloudflareresearch/vole-mole)
- **UOV (`ov-Ip-pkc`):** A. Kipnis, J. Patarin, L. Goubin, _Unbalanced Oil and Vinegar Signature Schemes_ (EUROCRYPT 1999) — [DOI 10.1007/3-540-48910-X_15](https://doi.org/10.1007/3-540-48910-X_15), and NIST specification at [uovsig.org](https://www.uovsig.org)
- **MAYO (`MAYO-1`):** W. Beullens, _MAYO: Practical Post-Quantum Signatures from Oil-and-Vinegar Maps_ — [ePrint 2021/1144](https://eprint.iacr.org/2021/1144), and NIST specification at [pqmayo.org](https://pqmayo.org)
- **FAEST / VOLE-in-the-Head (`FAEST-EM-128s`):** C. Baum et al., _Publicly Verifiable Zero-Knowledge and Post-Quantum Signatures from VOLE-in-the-Head_ (CRYPTO 2023) — [ePrint 2023/996](https://eprint.iacr.org/2023/996), and specification at [faest.info](https://faest.info)
- **SHAKE256:** NIST FIPS 202, _SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions_ — [DOI 10.6028/NIST.FIPS.202](https://doi.org/10.6028/NIST.FIPS.202)

**Note:** See the [test vectors][tests].

[00]: 00.md
[01]: 01.md
[02]: 02.md
[03]: 03.md
[04]: 04.md
[05]: 05.md
[06]: 06.md
[08]: 08.md
[09]: 09.md
[10]: 10.md
[13]: 13.md
[19]: 19.md
[20]: 20.md
[22]: 22.md
[28]: 28.md
[errors]: error_codes.md
[tests]: tests/XX-tests.md
