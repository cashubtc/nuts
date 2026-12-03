# NUT-XX: Hybrid Post-Quantum Blind Signatures

`optional`

`depends on: NUT-00, NUT-01, NUT-02, NUT-04, NUT-20`

`uses: NUT-06, NUT-08, NUT-09, NUT-10, NUT-13, NUT-22`

---

This specification defines **Keyset V4 (version byte `03`)**, extending Cashu's [v3 BLS12-381 + Nutroot][00] protocol to a **crypto-agile, hybrid post-quantum blind signature standard**.

A v4 proof carries both a classical [BLS12-381 blind signature](00.md#pairing-based-bls-blind-signatures) (`C`) and a publicly verifiable post-quantum blind signature (`C_pq`) bound to the same `(keyset_id, amount, secret)`. Both signatures **MUST** verify on issuance, receive, and spend:

- **Hybrid One-More Unforgeability (AND-security):** Forging ecash requires breaking **both** BLS12-381 **and** the keyset's post-quantum suite. Mint solvency survives both a cryptographically relevant quantum computer (CRQC) and any unforeseen classical cryptanalytic break of a post-quantum candidate.
- **Post-Quantum Statistical Blindness:** BLS12-381 multiplicative blinding (`B_ = r·Y`) is information-theoretically blind, and the post-quantum commitment (`B_pq`) uses independent 256-bit uniform randomness (`r_pq`) under SHAKE256, resisting Harvest-Now-Link-Later attacks.
- **Drop-In Cashu Compatibility:** Issuance remains strictly **2-move (1 round-trip), client-first, and zero-abort**, preserving [NUT-03][03], [NUT-04][04], [NUT-05][05], [NUT-08][08] blank outputs, [NUT-09][09]/[NUT-13][13] deterministic restore, [NUT-19][19] response caching, and [NUT-00](00.md#the-transaction-transcript) Nutroot transactions without extra endpoints or server session state.

## Cipher Suites

Every v4 keyset commits to a `cipher_suite` string in its [Keyset ID V4](02.md#keyset-id-v4).

| `cipher_suite`                        | Requirement            | Classical Half  | Post-Quantum Half                                   |        PQ Key Size         | Raw `C_pq_` Size | Proof `C_pq` Size |
| ------------------------------------- | ---------------------- | --------------- | --------------------------------------------------- | :------------------------: | :--------------: | :---------------: |
| `HYBRID_BLS12_381_POMFRIT_UOV_128S`   | **REQUIRED** (default) | BLS12-381 BDHKE | PoMFRIT-UOV (`ov-Ip-pkc` + `FAEST-EM-128s` VOLEitH) | `43,576 B` (or compressed) |     `128 B`      |     `~4.3 KB`     |
| `HYBRID_BLS12_381_POMFRIT_MAYO1_128S` | OPTIONAL               | BLS12-381 BDHKE | PoMFRIT-MAYO (`MAYO-1` + `FAEST-EM-128s` VOLEitH)   | `1,420 B` (or compressed)  |     `454 B`      |     `~6.7 KB`     |

Implementations supporting NUT-XX **MUST** implement `HYBRID_BLS12_381_POMFRIT_UOV_128S` and **MAY** implement additional suites. Wallets **MUST** reject keysets advertising an unrecognized `cipher_suite` (see [Error Codes][errors] `12004`).

### Keyset-Level Partially-Blind PQ Key

Classical BLS12-381 requires one G2 public key `K_amount` per supported denomination (`1, 2, 4, …`). In contrast, a v4 keyset holds **one single keyset-level post-quantum keypair `(pk_pq, sk_pq)`** shared across all denominations of that keyset. Denomination integrity is enforced by binding `(keyset_id, amount)` directly into the signed post-quantum digest and the public inputs of the zero-knowledge proof `C_pq`.

For `HYBRID_BLS12_381_POMFRIT_UOV_128S`, `pk_pq` is the canonical `ov-Ip-pkc` public key (`43,576 bytes`; compressed-key representations conforming to the `ov-Ip-pkc` verifier map **MAY** be used provided they expand deterministically to the same quadratic map $P_{\text{pk}_{\text{pq}}}$).

## Hybrid Protocol (`HYBRID_BLS12_381_POMFRIT_UOV_128S`)

### Notation and Constants

- `x`: the proof's decoded **33-byte** [Nutroot secret bytes](00.md#secret-bytes) (`bytes.fromhex(Proof.secret)`).
- `id_bytes`: the decoded **33-byte** [v4 keyset ID](02.md#keyset-id-v4) (leading byte `0x03`).
- `amount_be`: `amount` encoded as an unsigned **8-byte big-endian** integer (`u64_BE(amount)`).
- `r`: classical BLS12-381 blinding scalar in `Fr*` ([NUT-13][13] type `0x01`).
- `r_pq`: post-quantum blinding randomness, **32 uniform bytes** ([NUT-13][13] type `0x04`). `r_pq` **MUST** be generated independently of `r` and `k`.
- `salt`: 16-byte UOV signing salt (`ov-Ip`).
- `SHAKE256(data, L)` denotes the NIST FIPS 202 extendable-output function returning `L` bytes.

Domain separation tags (raw ASCII bytes, no trailing null):

```text
PQ_COM_DST  = b"Cashu_PQ_Com_v1"   # 15 bytes
PQ_SIGN_DST = b"Cashu_PQ_Sign_v1"  # 16 bytes
PQ_SALT_DST = b"Cashu_PQ_Salt_v1"  # 16 bytes
```

### 1. Blinding (`Alice`)

`Alice` computes both blinded outputs from `(x, r, r_pq)` **without** needing `amount` or `pk_pq`:

1. **Classical BLS12-381:**
   ```text
   Y  = hash_to_curve_G1(x)      # 48 bytes
   B_ = r · Y                    # 48 bytes (96 lowercase hex chars)
   ```
2. **Post-Quantum Commitment:**
   ```text
   B_pq = SHAKE256(PQ_COM_DST || x || r_pq, 48)   # 48 bytes (96 lowercase hex chars)
   ```
   The input `PQ_COM_DST (15 B) || x (33 B) || r_pq (32 B)` is **80 bytes** (`< 136`-byte SHAKE256 rate), requiring exactly one Keccak-f[1600] permutation inside the zero-knowledge circuit regardless of spending conditions committed in `x`.

`Alice` sends `BlindedMessage`:

```json
{
  "amount": <int>,
  "id": <66-char lowercase hex starting with "03">,
  "B_": <96-char lowercase hex>,
  "B_pq": <96-char lowercase hex>
}
```

For [NUT-08][08] blank outputs, `Alice` sets `"amount": 0`; `B_` and `B_pq` are computed identically and `Bob` imprints the final `amount` before signing.

### 2. Blind Signing (`Bob`)

Upon validating the request (active v4 keyset, valid inputs/quote, balanced amounts, valid Nutroot witnesses, and `(B_, B_pq)` never previously signed), `Bob` executes both signing halves atomically:

1. **Classical BLS12-381:**
   ```text
   C_ = a_amount · B_            # 48 bytes (96 lowercase hex chars)
   ```
2. **Post-Quantum UOV (`ov-Ip-pkc`):**
   - `Bob` chooses a 16-byte `salt`. Mints **SHOULD** derive `salt` deterministically with counter retry (`ctr = 0, 1, …`) to avoid RNG failures and guarantee idempotency across [NUT-19][19] retries:
     ```text
     salt = HMAC_SHA256(sk_pq, PQ_SALT_DST || id_bytes || u64_BE(amount) || B_pq || u32_BE(ctr))[:16]
     ```
   - `Bob` computes the 44-byte target vector $t \in \mathbb{F}_{256}^{44}$:
     ```text
     t = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 44)
     ```
     The input `PQ_SIGN_DST (16 B) || id_bytes (33 B) || u64_BE(amount) (8 B) || B_pq (48 B) || salt (16 B)` is **121 bytes** (`< 136`-byte SHAKE256 rate), again requiring exactly one Keccak-f[1600] permutation.
   - `Bob` computes a UOV preimage $s \in \mathbb{F}_{256}^{112}$ (`112 bytes`) satisfying $P_{\text{pk}_{\text{pq}}}(s) = t$ (incrementing `ctr` if the linear system is singular).
   - `Bob` forms `C_pq_ = s || salt` (`128 bytes` / `256` lowercase hex chars).

`Bob` persists `(id, B_, B_pq) -> (amount, C_, C_pq_)` for [NUT-09][09] restore and returns `BlindSignature`:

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

Upon receiving `BlindSignature`, `Alice` **MUST** verify both halves immediately before accepting the promise:

1. **Classical unblinding and pairing check:**
   ```text
   C = r⁻¹ · C_
   verify e(C, g2) == e(hash_to_curve_G1(x), K_amount)
   ```
2. **Post-quantum issuance verification (anti-pinning):**
   - Split `C_pq_` into `s = C_pq_[:112]` and `salt = C_pq_[112:128]`.
   - Recompute `t = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 44)`.
   - Verify $P_{\text{pk}_{\text{pq}}}(s) = t$ using the keyset's verified `pk_pq`. If false, `Alice` **MUST** reject the signature.

**Compact local storage & lazy proving:** `Alice` **MAY** store `(id, amount, secret, C, r_pq, C_pq_)` (`~290 bytes` per unspent proof) locally and compute `C_pq` lazily when serializing a token or building a spend request.

**Generating `C_pq` (`PoMFRIT.Prove`):** `Alice` produces a non-interactive **VOLE-in-the-Head** (`FAEST-EM-128s`) zero-knowledge proof of knowledge `C_pq` (`~4.3 KB`) for the relation:

- **Public inputs:** `(pk_pq, id_bytes, u64_BE(amount), x)`
- **Private witness:** `(r_pq, salt, s)`
- **Relation:**
  1. `B_pq = SHAKE256(PQ_COM_DST || x || r_pq, 48)`
  2. `t = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 44)`
  3. $P_{\text{pk}_{\text{pq}}}(s) = t$

The Fiat–Shamir transcript of `C_pq` **MUST** absorb `id_bytes || u64_BE(amount) || x` so the proof is bound non-malleably to the proof's keyset, amount, and secret.

### 4. Public Verification (`Carol` on Receive, `Bob` on Spend)

Anyone holding the v4 keyset's `K_amount` and `pk_pq` verifies a v4 `Proof` `(id, amount, secret, C, C_pq)` by checking **both**:

1. **Classical BLS12-381:** `e(C, g2) == e(hash_to_curve_G1(x), K_amount)` (individual or [NUT-00 batch verification](00.md#optional-batch-verification)).
2. **Post-Quantum PoMFRIT:** `PoMFRIT.Verify(pk_pq, id_bytes, u64_BE(amount), x, C_pq) == true`.

If **either** check fails, the verifier **MUST** reject the proof (`Bob` returns error `10002` when the PQ check fails, or `10001` when the classical check fails; see [Error Codes][errors]).

`Alice` **NEVER** reveals `r` or `r_pq` to `Carol` or `Bob`.

### `HYBRID_BLS12_381_POMFRIT_MAYO1_128S` (Optional Suite)

Identical protocol flow and domain separators, substituting `MAYO-1` (`|pk_pq| = 1,420 B`, `|C_pq_| = 454 B` with `16 B` salt and `32 B` target digest `t = SHAKE256(PQ_SIGN_DST || id_bytes || u64_BE(amount) || B_pq || salt, 32)`, `|C_pq| ≈ 6.7 KB`).

## PQ Public Key Distribution Endpoint

To keep `GET /v1/keys` lightweight across multi-unit mints, v4 keysets in `GET /v1/keys` and `GET /v1/keysets` carry `cipher_suite` and `pq_key_hash` (`SHA256(pq_key)`, 64 lowercase hex chars), and expose the raw PQ key at an immutable endpoint:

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
3. Cache `pq_key` permanently indexed by `id` (fetching once per keyset lifetime).

For [NUT-22][22] blind authentication keysets with version byte `03`, the corresponding endpoint is `GET /v1/auth/blind/keys/{keyset_id}/pq`.

## Transaction Transcript and Nutroot Integration

V4 keysets inherit all [v3 Nutroot transaction rules](00.md#04---transactions-v3-keysets), with two strictly-ascending TLV field additions in [NUT-00](00.md#the-transaction-transcript):

- **Proof input (`0x11`):** field `05` = `SHA256(C_pq)` (32 bytes), present **if and only if** the proof's keyset has version byte `03`.
- **Blinded message output (`0x21`):** field `04` = `B_pq` (48 bytes), present **if and only if** the output's keyset has version byte `03`.

As with `B_`, a transaction **MUST NOT** contain duplicate `B_pq` commitments across its outputs, and a mint **MUST** reject any previously-seen `B_pq` on a non-restore request (error `10003`, or idempotent return via [NUT-09][09]). Mints **MUST** accept transactions that mix v3 (`02`) and v4 (`03`) inputs/outputs (or pre-v3 inputs to v4 outputs on `/v1/swap`), enabling atomic user migration from legacy and v3 keysets to v4.

## Security Considerations

1. **Quantum Threat Boundary (Phase 1 vs. Spend Authorization):** This NUT makes Cashu's **blind signatures** post-quantum safe — preventing a quantum adversary from forging unbacked ecash or deanonymizing historical issuance transcripts. User-side **Nutroot spend authorization** (`Proof.secret` `secp256k1` keys, BIP-340 Schnorr witnesses, [NUT-20][20] quote locks, and [NUT-28][28] P2BK ECDH) remains classical `secp256k1` in this specification. In particular, a CRQC running Shor's algorithm on a publicly visible `secp256k1` secret `P` can recover `dlog_G(P)` and spend via the key path (even bypassing a [NUT-10](10.md#the-internal-key) NUMS script tree). Wallets **SHOULD** keep bearer secrets private until spend; upgrading spend-authorization witnesses and P2BK to hybrid `ML-DSA` / `ML-KEM` is left to a companion Nutroot PQ-witness NUT.
2. **Independent Blinding Randomness:** Reusing or deriving `r_pq` from `r` violates domain separation. Wallets **MUST** derive `r_pq` via [NUT-13](13.md#v4-pq-blinding-factor) type `0x04` (or an independent 256-bit CSPRNG draw).
3. **Request Payload Limits:** Because v4 `Proof.C_pq` is `~4.3 KB` (`~8.6 KB` hex in JSON requests), mints supporting NUT-XX **SHOULD** configure HTTP body limits and [NUT-06][06] `max_array_length` accordingly, and configure HTTP header limits `>= 16 KB` when serving [NUT-22][22] `authB` headers.

## Mint info setting

The [NUT-06][06] `nuts` object advertises support and available cipher suites:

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

- `supported_suites`: non-empty array of cipher suite identifiers the mint accepts for v4 keysets.
- `preferred_suite`: cipher suite identifier wallets **SHOULD** prefer when multiple v4 suites are active.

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
