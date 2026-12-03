# NUT-XX: Hybrid Post-Quantum Blind Signatures

`optional`

`depends on: NUT-00, NUT-01, NUT-02, NUT-04, NUT-20`

`uses: NUT-06, NUT-08, NUT-09, NUT-10, NUT-13, NUT-22`

---

This specification defines **Keyset V4 (version byte `03`)**, extending Cashu's [v3 BLS12-381 + Nutroot][00] protocol with **hybrid post-quantum blind signatures**.

A v4 proof carries two blind signatures bound to the same `(keyset_id, amount, secret)`:

1. The classical [BLS12-381 blind signature](00.md#pairing-based-bls-blind-signatures) (`C`).
2. A publicly verifiable post-quantum blind signature (`C_pq`) based on [PoMFRIT](https://eprint.iacr.org/2026/109) (built from [UOV](https://www.uovsig.org) or [MAYO](https://pqmayo.org) signatures and [FAEST](https://faest.info) zero-knowledge proofs).

Both signatures **MUST** verify when tokens are issued, received, and spent:

- **Hybrid security (unforgeability):** To forge ecash, an attacker must break **both** BLS12-381 **and** the keyset's post-quantum scheme. Even if a future quantum computer breaks BLS12-381, mints stay safe. Even if a flaw is later found in the post-quantum scheme, mints remain at least as safe as classical BLS12-381.
- **Post-quantum privacy (blindness):** BLS12-381 blinding (`B_ = r * Y`) already hides `x` against any quantum attacker. The post-quantum side hides `x` inside a [SHAKE256](https://doi.org/10.6028/NIST.FIPS.202) hash commitment (`B_pq`) using an independent random 32-byte value (`r_pq`), so a mint recording old traffic cannot link past blinded outputs to tokens spent later.
- **Same 1-round-trip flow and no new endpoints:** Like existing Cashu, `Alice` sends one request and `Bob` sends one response, with no retries, no server session state, and **no new HTTP endpoints**. [NUT-06][06] `GET /v1/info` signals that v4 post-quantum keysets are available, and existing key endpoints ([NUT-01][01], [NUT-02][02], [NUT-22][22]) deliver the keyset data.

## Cipher Suites

Every v4 keyset commits to a `cipher_suite` string in its [Keyset ID V4](02.md#keyset-id-v4), making it straightforward to add or rotate post-quantum schemes in the future.

| `cipher_suite`                        | Requirement            | Classical Half  | Post-Quantum Half                                                                                                                                                   | PQ Key Size | Raw `C_pq_` Size | Proof `C_pq` Size |
| ------------------------------------- | ---------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------: | :--------------: | :---------------: |
| `HYBRID_BLS12_381_POMFRIT_UOV_128S`   | **REQUIRED** (default) | BLS12-381 BDHKE | [PoMFRIT](https://eprint.iacr.org/2026/109) with [UOV](https://www.uovsig.org) (`ov-Ip-pkc`) + [FAEST](https://eprint.iacr.org/2023/996) (`FAEST-EM-128s`)          | `43,576 B`  |     `128 B`      |     `~4.3 KB`     |
| `HYBRID_BLS12_381_POMFRIT_MAYO1_128S` | OPTIONAL               | BLS12-381 BDHKE | [PoMFRIT](https://eprint.iacr.org/2026/109) with [MAYO](https://eprint.iacr.org/2021/1144) (`MAYO-1`) + [FAEST](https://eprint.iacr.org/2023/996) (`FAEST-EM-128s`) |  `1,420 B`  |     `454 B`      |     `~6.7 KB`     |

Implementations supporting NUT-XX **MUST** implement `HYBRID_BLS12_381_POMFRIT_UOV_128S` and **MAY** implement additional suites. Wallets **MUST** reject keysets advertising an unrecognized `cipher_suite` (see [Error Codes][errors] `12004`).

### One Post-Quantum Key per Keyset

Classical BLS12-381 uses one G2 public key `K_amount` for each denomination (`1, 2, 4, ...`). Rather than shipping 64 separate post-quantum public keys, a v4 keyset uses **one single post-quantum keypair `(pk_pq, sk_pq)`** shared across every denomination in that keyset.

To prevent a signature for one amount (such as `1`) from being reused for another amount (such as `8`), both `keyset_id` and `amount` are hashed into the value `Bob` signs and included as public inputs when anyone verifies `C_pq`.

## Keyset Discovery and Key Exchange

NUT-XX introduces **no new HTTP endpoints**:

1. **Availability (`GET /v1/info`, [NUT-06][06]):** The mint advertises v4 post-quantum keyset support under `"nuts": { "XX": ... }` (see [Mint info setting](#mint-info-setting)).
2. **Keyset index (`GET /v1/keysets`, [NUT-02][02], and `GET /v1/auth/blind/keysets`, [NUT-22][22]):** Each v4 keyset entry includes `"cipher_suite"` and `"pq_key_hash"` (`hex_encode(SHA256(pq_key_bytes))`, 64 lowercase hex characters) without including the raw `pq_key`.
3. **Public keys (`GET /v1/keys`, `GET /v1/keys/{keyset_id}`, [NUT-01][01]/[NUT-02][02], and `GET /v1/auth/blind/keys`, `GET /v1/auth/blind/keys/{keyset_id}`, [NUT-22][22]):** Each v4 keyset entry in `GetKeysResponse` includes `"cipher_suite"` and `"pq_key"` (`base64url_encode(pq_key_bytes)`).

When a wallet loads a v4 keyset from `GetKeysResponse`, it **MUST**:

1. Decode `pq_key_bytes = base64url_decode(pq_key)` and verify its exact length matches `cipher_suite` (`43,576` bytes for `HYBRID_BLS12_381_POMFRIT_UOV_128S`, `1,420` bytes for `HYBRID_BLS12_381_POMFRIT_MAYO1_128S`).
2. If the wallet also fetched `pq_key_hash` from `/v1/keysets`, verify `hex_encode(SHA256(pq_key_bytes)) == pq_key_hash`.
3. Recompute the keyset ID using [`derive_keyset_id_v4`](02.md#keyset-id-v4) over `(keys, unit, input_fee_ppk, cipher_suite, pq_key_bytes)` and verify it equals `id`.
4. Cache `pq_key_bytes` locally indexed by `id`.

## Function Definitions

Every helper and cryptographic function used in this specification is defined below.

### Encoding and Hash Functions

- `u32_BE(n) -> bytes`: Encodes unsigned integer `n` (`0 <= n < 2^32`) as 4 big-endian bytes.
- `u64_BE(n) -> bytes`: Encodes unsigned integer `n` (`0 <= n < 2^64`) as 8 big-endian bytes.
- `hex_encode(b) -> str`: Encodes byte string `b` as lowercase hexadecimal ASCII (`2 * len(b)` chars).
- `hex_decode(s) -> bytes`: Decodes even-length hexadecimal string `s` into raw bytes.
- `base64url_encode(b) -> str`: Encodes byte string `b` using URL-safe Base64 ([RFC 4648 Section 5](https://www.rfc-editor.org/rfc/rfc4648#section-5)) with no `=` padding characters.
- `base64url_decode(s) -> bytes`: Decodes unpadded URL-safe Base64 string `s` ([RFC 4648 Section 5](https://www.rfc-editor.org/rfc/rfc4648#section-5)) into raw bytes, rejecting non-canonical characters or padding.
- `SHA256(data) -> bytes`: Computes the 32-byte SHA-256 digest of `data` ([NIST FIPS 180-4](https://doi.org/10.6028/NIST.FIPS.180-4)).
- `HMAC_SHA256(key, msg) -> bytes`: Computes the 32-byte HMAC-SHA256 tag of `msg` under `key` ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)).
- `SHAKE256(data, L) -> bytes`: Computes `L` output bytes from the SHAKE256 extendable-output function ([NIST FIPS 202](https://doi.org/10.6028/NIST.FIPS.202)) on input `data`.
- `aes128_ctr(key, iv, num_bytes) -> bytes`: Encrypts `num_bytes` of zero bytes using AES-128 in big-endian counter mode ([NIST SP 800-38A](https://doi.org/10.6028/NIST.SP.800-38A)) with 16-byte `key` and 16-byte initial counter block `iv`, returning `num_bytes` pseudorandom bytes.

### Classical BLS12-381 Functions (from NUT-00)

- `hash_to_curve_G1(x) -> G1Point`: Maps 33-byte secret `x` to a BLS12-381 `G1` point `Y`, defined in [NUT-00 (`hash_to_curve_G1`)](00.md#hash_to_curve_g1x-bytes---g1-point-y).
- `e(P, Q) -> GTElement`: Evaluates the BLS12-381 optimal Ate pairing of `G1` point `P` and `G2` point `Q`, defined in [NUT-00 (Pairing-based BLS blind signatures)](00.md#pairing-based-bls-blind-signatures).
- `s * P -> G1Point`: Scalar multiplication of BLS12-381 `G1` point `P` by scalar `s` in `Fr`, where `r^-1` is the multiplicative inverse of `r` modulo `BLS_FR_ORDER` ([NUT-00](00.md#pairing-based-bls-blind-signatures)).

### UOV (`ov-Ip-pkc`) Functions

The default suite uses the `ov-Ip-pkc` parameter set from the [UOV specification](https://www.uovsig.org) ([Kipnis, Patarin, Goubin, EUROCRYPT 1999](https://doi.org/10.1007/3-540-48910-X_15)):

- Finite field `GF(256)` defined by polynomial `x^8 + x^4 + x^3 + x + 1` (`0x11b`), with each byte holding one field element (bit 0 is constant term `1`, bit 7 is `x^7`).
- Parameters: `n = 112` variables (`v = 68` vinegar, `m = 44` oil), `m = 44` equations, `len(seed_pk) = 16` bytes, `len(salt) = 16` bytes, `len(pk_pq) = 43,576` bytes, `len(s) = 112` bytes, `len(t) = 44` bytes.

- `gf256_add(a, b) -> byte`: Returns `a XOR b`.
- `gf256_mul(a, b) -> byte`: Multiplies bytes `a` and `b` as polynomials over `GF(2)` and reduces modulo `0x11b`:
  ```text
  function gf256_mul(a, b):
      res = 0
      for bit in 0..7:
          if (b & 1) != 0:
              res = res XOR a
          carry = a & 0x80
          a = (a << 1) & 0xFF
          if carry != 0:
              a = a XOR 0x1B
          b = b >> 1
      return res
  ```
- `uov_expand_pk(pk_pq) -> (P1, P2, P3)`: Expands the 43,576-byte `ov-Ip-pkc` public key into its three quadratic coefficient arrays per [uovsig.org](https://www.uovsig.org):
  1. Split `seed_pk = pk_pq[0:16]` (`16` bytes) and `P3 = pk_pq[16:43576]` (`990 * 44 = 43,560` bytes, upper-triangular `44 x 44` blocks across `44` equations).
  2. Compute `raw = aes128_ctr(seed_pk, 16 zero bytes, 234872)`.
  3. Split `P1 = raw[0:103224]` (`2346 * 44` bytes, upper-triangular `68 x 68` blocks across `44` equations) and `P2 = raw[103224:234872]` (`2992 * 44` bytes, `68 x 44` blocks across `44` equations).
  4. Return `(P1, P2, P3)`.
- `uov_eval(pk_pq, s) -> t`: Evaluates all `m = 44` public quadratic polynomials on the 112-byte vector `s = (s[0], ..., s[111])` over `GF(256)` and returns the 44-byte vector `t`:
  ```text
  function uov_eval(pk_pq, s):
      (P1, P2, P3) = uov_expand_pk(pk_pq)
      t = array of 44 zero bytes

      # Vinegar-vinegar terms (P1): 0 <= i <= j < 68
      idx = 0
      for i in 0..67:
          for j in i..67:
              prod = gf256_mul(s[i], s[j])
              for k in 0..43:
                  t[k] = gf256_add(t[k], gf256_mul(P1[idx * 44 + k], prod))
              idx += 1

      # Vinegar-oil cross terms (P2): 0 <= i < 68, 68 <= j < 112
      idx = 0
      for i in 0..67:
          for j in 68..111:
              prod = gf256_mul(s[i], s[j])
              for k in 0..43:
                  t[k] = gf256_add(t[k], gf256_mul(P2[idx * 44 + k], prod))
              idx += 1

      # Oil-oil terms (P3): 68 <= i <= j < 112
      idx = 0
      for i in 68..111:
          for j in i..111:
              prod = gf256_mul(s[i], s[j])
              for k in 0..43:
                  t[k] = gf256_add(t[k], gf256_mul(P3[idx * 44 + k], prod))
              idx += 1

      return t
  ```
- `uov_sign(sk_pq, t, salt) -> s | FAIL`: Computes a 112-byte `ov-Ip-pkc` signature `s` satisfying `uov_eval(pk_pq, s) == t` using `Bob`'s secret key `sk_pq = (seed_sk, O, P1, S_mat)` per [uovsig.org](https://www.uovsig.org):
  1. Derive 68 vinegar bytes `v_vec = SHAKE256(t || salt || sk_pq.seed_sk, 68)`.
  2. Evaluate the vinegar-only quadratic terms over `P1` (the `0 <= i <= j < 68` loop from `uov_eval` on `v_vec`), producing a 44-byte vector `y_v`, and compute `rhs = t XOR y_v`.
  3. Substitute `v_vec` into the linear secret trapdoor matrix `S_mat` to build the `44 x 44` linear matrix `L` over `GF(256)`.
  4. Solve `L * y = rhs` by Gaussian elimination over `GF(256)` using `gf256_add` and `gf256_mul`. If `L` is not invertible, return `FAIL`.
  5. Apply the secret oil subspace matrix `O` (`68 x 44`) over `GF(256)`: set `x_v = v_vec XOR (O * y)` and `x_o = y`, returning `s = x_v || x_o` (`112` bytes).

### MAYO-1 Functions (Optional Suite)

The optional `HYBRID_BLS12_381_POMFRIT_MAYO1_128S` suite uses the `MAYO-1` parameter set from the [MAYO specification](https://pqmayo.org) ([Beullens, ePrint 2021/1144](https://eprint.iacr.org/2021/1144)):

- Finite field `GF(16)` defined by polynomial `x^4 + x + 1` (`0x13`), packed two 4-bit elements per byte (low nibble first).
- Parameters: `n = 86`, `m = 78`, `o = 8`, `k = 10` (`v = n - o = 78`), `len(seed_pk) = 16` bytes, `len(salt) = 24` bytes, `len(pk_pq) = 1,420` bytes (`seed_pk` 16 B || `P3` 1,404 B), `len(s) = 430` bytes (`k * n / 2`), `len(C_pq_) = 454` bytes (`s || salt`), `len(t) = 39` bytes (`m / 2`).

- `gf16_add(a, b) -> nibble`: Returns `(a XOR b) & 0x0F`.
- `gf16_mul(a, b) -> nibble`: Multiplies 4-bit values `a` and `b` over `GF(2)` and reduces modulo `0x13`:
  ```text
  function gf16_mul(a, b):
      res = 0
      for bit in 0..3:
          if (b & 1) != 0:
              res = res XOR a
          carry = a & 0x08
          a = (a << 1) & 0x0F
          if carry != 0:
              a = a XOR 0x03
          b = b >> 1
      return res
  ```
- `mayo_expand_pk(pk_pq) -> (P1, P2, P3)`: Splits `seed_pk = pk_pq[0:16]` and `P3 = pk_pq[16:1420]`, and expands `(P1, P2)` from `seed_pk` using `aes128_ctr` per [pqmayo.org](https://pqmayo.org) Algorithm 5 (`ExpandPK`).
- `mayo_eval(pk_pq, s) -> t`: Unpacks the 430-byte vector `s` into `k = 10` vectors of `n = 86` nibbles in `GF(16)`, expands `(P1, P2, P3) = mayo_expand_pk(pk_pq)`, evaluates the whipped quadratic map over `GF(16)` using `gf16_add` and `gf16_mul` per [pqmayo.org](https://pqmayo.org) Algorithm 9 (`Verify`), and packs the resulting `m = 78` nibbles into 39 bytes `t`.
- `mayo_sign(sk_pq, t, salt) -> s | FAIL`: Samples vinegar vectors deterministically from `(sk_pq.seed_sk, t, salt)` via `SHAKE256`, solves the whipped `78 x 80` linear system over `GF(16)` via Gaussian elimination per [pqmayo.org](https://pqmayo.org) Algorithm 8 (`Sign`) (returning `FAIL` if under-rank), and returns the 430-byte packed signature `s` satisfying `mayo_eval(pk_pq, s) == t`.

### PoMFRIT VOLE-in-the-Head Proof Functions

`C_pq` is generated and verified using the [PoMFRIT](https://eprint.iacr.org/2026/109) blind signature construction instantiated with the [FAEST-EM-128s](https://eprint.iacr.org/2023/996) VOLE-in-the-Head proof system (`lambda = 128` bits security, `tau = 11` parallel trees with depths `k0 = 12` for the first `t0 = 7` trees and `k1 = 11` for the remaining `t1 = 4` trees, and QuickSilver degree-2 checks over `GF(2^128)`; see [faest.info](https://faest.info) and Cloudflare's [`vole-mole`](https://github.com/cloudflareresearch/vole-mole)).

The proof engine uses three building blocks defined in [FAEST (ePrint 2023/996)](https://eprint.iacr.org/2023/996) and [PoMFRIT (ePrint 2026/109)](https://eprint.iacr.org/2026/109):

- **Batch All-but-One Vector Commitment (`bavc_*`):**
  - `bavc_commit(root_seed, iv, tau, depths) -> (h_com, vole_u, vole_V, c_corr, tree_state)`: Builds `tau = 11` binary GGM PRG trees from `(root_seed, iv)` using `aes128_ctr` and `SHAKE256` per FAEST Section 5, hashes all leaf commitments into a single 32-byte root commitment `h_com`, derives the small VOLE secret vector `vole_u` and tag matrix `vole_V` across all circuit witness bits plus 128 masking bits, and outputs the consistency correction vectors `c_corr`.
  - `bavc_open(tree_state, open_indices) -> bavc_decom`: Given one hidden leaf index per tree (`open_indices`), returns the `tau = 11` sibling copaths and hidden-leaf commitment digests (`bavc_decom`) that let a verifier reconstruct every leaf except the hidden one in each tree.
  - `bavc_reconstruct(bavc_decom, c_corr, open_indices, iv) -> (h_com, vole_Q)`: Recomputes the verifier's VOLE key matrix `vole_Q` (with consistency corrections `c_corr` applied) and recomputed root commitment `h_com` from `bavc_decom`, `open_indices`, and `iv`, satisfying `vole_Q = vole_V XOR (vole_u * Delta)` where `Delta` is determined by `open_indices`.
- **QuickSilver Degree-2 Circuit Check (`quicksilver_*`):**
  - `quicksilver_prove(witness_wires, vole_u, vole_V, ch_2, constraints) -> (a_tilde, b_tilde)`: Evaluates every degree-2 constraint in `constraints` over authenticated VOLE wires, folds them into one random linear combination weighted by powers of `ch_2` in `GF(2^128)`, masks with the 128-bit VOLE mask, and outputs two 16-byte check values `(a_tilde, b_tilde)`.
  - `quicksilver_verify(masked_wires, vole_Q, ch_2, constraints, a_tilde, b_tilde) -> bool`: Evaluates the matching public-coin check equation over `vole_Q`, masked wires `masked_wires`, challenge `ch_2`, and public inputs in `constraints`, returning `true` if and only if the folded MAC equals `a_tilde * Delta XOR b_tilde`.
- **Circuit Constraint Builders (`constraints_*`):**
  - `constraints_uov(pk_pq, id_bytes, amount_be, x) -> constraints`: Builds the degree-2 constraint list over `(r_pq, salt, s)` and intermediate Keccak-f[1600] chi-step wires enforcing:
    1. `B_pq = SHAKE256(PQ_COM_DST || x || r_pq, 48)` (1 Keccak-f[1600] permutation, 80-byte input)
    2. `t = SHAKE256(PQ_SIGN_DST || id_bytes || amount_be || B_pq || salt, 44)` (1 Keccak-f[1600] permutation, 121-byte input)
    3. `uov_eval(pk_pq, s) == t` (`m = 44` quadratic equations over `GF(256)`)
  - `constraints_mayo1(pk_pq, id_bytes, amount_be, x) -> constraints`: Builds the degree-2 constraint list over `(r_pq, salt, s)` and intermediate Keccak-f[1600] chi-step wires enforcing:
    1. `B_pq = SHAKE256(PQ_COM_DST || x || r_pq, 48)` (1 Keccak-f[1600] permutation, 80-byte input)
    2. `t = SHAKE256(PQ_SIGN_DST || id_bytes || amount_be || B_pq || salt, 39)` (1 Keccak-f[1600] permutation, 129-byte input with 24-byte `salt`)
    3. `mayo_eval(pk_pq, s) == t` (`m = 78` quadratic equations over `GF(16)`)

Using these blocks, the Cashu proof functions are defined as follows:

- `pomfrit_uov_prove(pk_pq, id_bytes, amount, x, r_pq, salt, s) -> C_pq`:
  1. Set `amount_be = u64_BE(amount)` and build `constraints = constraints_uov(pk_pq, id_bytes, amount_be, x)`.
  2. Collect all private witness bits `w` (the bits of `r_pq`, `salt`, `s`, and the intermediate Keccak-f[1600] round-output wires for both permutations).
  3. Sample fresh 32-byte `root_seed` and 16-byte `iv` from a CSPRNG. Run `(h_com, vole_u, vole_V, c_corr, tree_state) = bavc_commit(root_seed, iv, 11, [12, 12, 12, 12, 12, 12, 12, 11, 11, 11, 11])`.
  4. Compute the first Fiat-Shamir challenge:
     ```text
     mu   = SHAKE256(PQ_PROOF_DST || id_bytes || amount_be || x || SHA256(pk_pq), 64)
     ch_1 = SHAKE256(mu || h_com || c_corr || iv, 32)
     ```
  5. Compute masked witness `d = w XOR vole_u`, then derive QuickSilver challenge `ch_2 = SHAKE256(ch_1 || d, 32)`.
  6. Run `(a_tilde, b_tilde) = quicksilver_prove(w, vole_u, vole_V, ch_2, constraints)`.
  7. Grind 32-bit counter `ctr_pow` per `FAEST-EM-128s` until `ch_3 = SHAKE256(ch_2 || a_tilde || b_tilde || u32_BE(ctr_pow), 16)` has its required trailing zero bits, and split `ch_3` into the `tau = 11` leaf indices `open_indices`.
  8. Run `bavc_decom = bavc_open(tree_state, open_indices)` and serialize `C_pq = iv || c_corr || d || a_tilde || b_tilde || bavc_decom || ch_3 || u32_BE(ctr_pow)` (`~4.3 KB`).

- `pomfrit_uov_verify(pk_pq, id_bytes, amount, x, C_pq) -> bool`:
  1. Parse `C_pq` into `(iv, c_corr, d, a_tilde, b_tilde, bavc_decom, ch_3, ctr_pow)`. If byte lengths are invalid or `ch_3` lacks the required trailing zero bits, return `false`.
  2. Split `ch_3` into the `tau = 11` leaf indices `open_indices` and run `(h_com, vole_Q) = bavc_reconstruct(bavc_decom, c_corr, open_indices, iv)`.
  3. Set `amount_be = u64_BE(amount)` and recompute the Fiat-Shamir transcript:
     ```text
     mu         = SHAKE256(PQ_PROOF_DST || id_bytes || amount_be || x || SHA256(pk_pq), 64)
     ch_1       = SHAKE256(mu || h_com || c_corr || iv, 32)
     ch_2       = SHAKE256(ch_1 || d, 32)
     ch_3_check = SHAKE256(ch_2 || a_tilde || b_tilde || u32_BE(ctr_pow), 16)
     ```
     If `ch_3_check != ch_3`, return `false`.
  4. Build `constraints = constraints_uov(pk_pq, id_bytes, amount_be, x)` and return `quicksilver_verify(d, vole_Q, ch_2, constraints, a_tilde, b_tilde)`.

- `pomfrit_mayo1_prove(pk_pq, id_bytes, amount, x, r_pq, salt, s) -> C_pq` and `pomfrit_mayo1_verify(pk_pq, id_bytes, amount, x, C_pq) -> bool`:
  Identical to `pomfrit_uov_prove` and `pomfrit_uov_verify`, calling `constraints_mayo1(pk_pq, id_bytes, amount_be, x)` instead of `constraints_uov(...)` (yielding `C_pq` of `~6.7 KB`).

- **Top-level suite dispatch functions:**
  - `pomfrit_prove(cipher_suite, pk_pq, id_bytes, amount, x, r_pq, salt, s) -> C_pq`: Calls `pomfrit_uov_prove` when `cipher_suite == "HYBRID_BLS12_381_POMFRIT_UOV_128S"`, `pomfrit_mayo1_prove` when `cipher_suite == "HYBRID_BLS12_381_POMFRIT_MAYO1_128S"`, and fails with error `12004` otherwise.
  - `pomfrit_verify(cipher_suite, pk_pq, id_bytes, amount, x, C_pq) -> bool`: Calls `pomfrit_uov_verify` when `cipher_suite == "HYBRID_BLS12_381_POMFRIT_UOV_128S"`, `pomfrit_mayo1_verify` when `cipher_suite == "HYBRID_BLS12_381_POMFRIT_MAYO1_128S"`, and returns `false` otherwise.

## Hybrid Protocol (`HYBRID_BLS12_381_POMFRIT_UOV_128S`)

### Constants and Domain Tags

- `x`: decoded **33-byte** [Nutroot secret bytes](00.md#secret-bytes) (`hex_decode(Proof.secret)`).
- `id_bytes`: decoded **33-byte** [v4 keyset ID](02.md#keyset-id-v4) (leading byte `0x03`).
- `r`: classical BLS12-381 blinding scalar in `Fr*` ([NUT-13][13] type `0x01`).
- `r_pq`: post-quantum blinding value, **32 random bytes** ([NUT-13](13.md#v4-pq-blinding-factor) type `0x04`). `r_pq` **MUST** be generated independently of `r` and `k`.

Domain separation tags (raw ASCII bytes, no trailing null):

```text
PQ_COM_DST   = b"Cashu_PQ_Com_v1"    # 15 bytes
PQ_SIGN_DST  = b"Cashu_PQ_Sign_v1"   # 16 bytes
PQ_SALT_DST  = b"Cashu_PQ_Salt_v1"   # 16 bytes
PQ_PROOF_DST = b"Cashu_PQ_Proof_v1"  # 17 bytes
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
   - `Bob` loops `ctr = 0, 1, ...` until signing succeeds (deterministic `salt` ensures [NUT-19][19] retries always produce the same response):
     ```text
     salt = HMAC_SHA256(sk_pq.seed_sk, PQ_SALT_DST || id_bytes || u64_BE(amount) || B_pq || u32_BE(ctr))[:16]
     t    = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 44)
     s    = uov_sign(sk_pq, t, salt)
     if s == FAIL:
         continue   # increment ctr and retry
     ```
     The input to `t` is **121 bytes** (`16 + 33 + 8 + 48 + 16`), which again fits in a single 136-byte SHAKE256 block.
   - `Bob` forms `C_pq_ = s || salt` (`128 bytes` / `256` lowercase hex chars).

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
   ```text
   s    = C_pq_[0:112]
   salt = C_pq_[112:128]
   t    = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 44)
   verify uov_eval(pk_pq, s) == t
   ```
   If either check fails, `Alice` **MUST** reject the signature.

**Compact wallet storage & lazy proving:** While a coin sits in `Alice`'s wallet, she **MAY** store `(id, amount, secret, C, r_pq, C_pq_)` (`~290 bytes` per coin) and call `pomfrit_prove` right before sending or spending it:

```text
C_pq = pomfrit_prove(cipher_suite, pk_pq, id_bytes, amount, x, r_pq, salt, s)
```

### 4. Public Verification (`Carol` on Receive, `Bob` on Spend)

Anyone holding the v4 keyset's `K_amount` and `pk_pq` verifies a v4 `Proof` `(id, amount, secret, C, C_pq)` by checking **both**:

1. **Classical BLS12-381:** `e(C, g2) == e(hash_to_curve_G1(x), K_amount)` (individually or via [NUT-00 batch verification](00.md#optional-batch-verification)).
2. **Post-Quantum PoMFRIT:** `pomfrit_verify(cipher_suite, pk_pq, id_bytes, amount, x, C_pq) == true`.

If **either** check fails, the verifier **MUST** reject the proof (`Bob` returns error `10002` when the PQ check fails, or `10001` when the classical check fails; see [Error Codes][errors]).

`Alice` **NEVER** reveals `r`, `r_pq`, `salt`, or `s` to `Carol` or `Bob`.

### Optional Suite: `HYBRID_BLS12_381_POMFRIT_MAYO1_128S`

Follows Steps 1–4 identically with `MAYO-1` sizes and functions:

- `salt` is `24` bytes (`HMAC_SHA256(...)[:24]`) and `t` is `39` bytes (`SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 39)` — 129-byte input, 1 SHAKE256 block).
- `Bob` calls `mayo_sign(sk_pq, t, salt)` producing 430-byte `s` and 454-byte `C_pq_ = s || salt`.
- `Alice` verifies `mayo_eval(pk_pq, s) == t` on issuance and calls `pomfrit_prove("HYBRID_BLS12_381_POMFRIT_MAYO1_128S", ...)` (`~6.7 KB` `C_pq`).
- Verifiers call `pomfrit_verify("HYBRID_BLS12_381_POMFRIT_MAYO1_128S", ...)`.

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

The [NUT-06][06] `GET /v1/info` response signals availability of v4 post-quantum keysets under `"nuts"`:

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

- `supported`: `true` when the mint offers v4 (`03`) post-quantum keysets.
- `supported_suites`: non-empty list of cipher suite identifiers the mint supports for v4 keysets.
- `preferred_suite`: cipher suite identifier wallets **SHOULD** pick when multiple v4 suites are active.

## References

- **PoMFRIT (VOLE-in-the-Head blind signatures):** C. Baum, J. Beckmann, W. Beullens, P. Mukherjee, C. Rechberger, _Concretely Efficient Blind Signatures Based on VOLE-in-the-Head Proofs and the MAYO Trapdoor_ — [ePrint 2026/109](https://eprint.iacr.org/2026/109)
- **PoMFRIT-UOV reference implementation:** Cloudflare Research, [`vole-mole`](https://github.com/cloudflareresearch/vole-mole)
- **UOV (`ov-Ip-pkc`):** A. Kipnis, J. Patarin, L. Goubin, _Unbalanced Oil and Vinegar Signature Schemes_ (EUROCRYPT 1999) — [DOI 10.1007/3-540-48910-X_15](https://doi.org/10.1007/3-540-48910-X_15), and NIST specification at [uovsig.org](https://www.uovsig.org)
- **MAYO (`MAYO-1`):** W. Beullens, _MAYO: Practical Post-Quantum Signatures from Oil-and-Vinegar Maps_ — [ePrint 2021/1144](https://eprint.iacr.org/2021/1144), and NIST specification at [pqmayo.org](https://pqmayo.org)
- **FAEST / VOLE-in-the-Head (`FAEST-EM-128s`):** C. Baum et al., _Publicly Verifiable Zero-Knowledge and Post-Quantum Signatures from VOLE-in-the-Head_ (CRYPTO 2023) — [ePrint 2023/996](https://eprint.iacr.org/2023/996), and specification at [faest.info](https://faest.info)
- **SHAKE256:** NIST FIPS 202, _SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions_ — [DOI 10.6028/NIST.FIPS.202](https://doi.org/10.6028/NIST.FIPS.202)
- **SHA-256:** NIST FIPS 180-4, _Secure Hash Standard (SHS)_ — [DOI 10.6028/NIST.FIPS.180-4](https://doi.org/10.6028/NIST.FIPS.180-4)
- **AES-CTR:** NIST SP 800-38A, _Recommendation for Block Cipher Modes of Operation_ — [DOI 10.6028/NIST.SP.800-38A](https://doi.org/10.6028/NIST.SP.800-38A)
- **HMAC & Base64url:** [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104), [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648)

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
