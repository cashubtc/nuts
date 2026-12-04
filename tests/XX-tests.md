# NUT-XX Test Vectors

These test vectors cover [NUT-XX](../XX.md) (**Keyset V4**, version byte `03`): hybrid BLS12-381 + PoMFRIT post-quantum blind signatures on top of Cashu's Nutroot transaction model.

All byte values below are reproducible from the stated inputs using standard SHA-256, HMAC-SHA256, SHAKE256, secp256k1, and CBOR.

## Synthetic PQ Public Key Fixtures

To keep test vectors compact while pinning exact byte lengths and SHA-256 key commitments, the fixtures derive deterministic `pq_key` byte arrays using `SHAKE256`:

```shell
# UOV ov-Ip-pkc (43,576 bytes)
pq_key_uov      = SHAKE256(b"Cashu_TestVector_UOV_ov_Ip_pkc_PK_v1", 43576)
pq_key_uov_hash = 11d0976d541bc6a439af0d0ef1a2dddb9e2d6e4c09bc8c7f53e6d61870dbbc8c
```

## Keyset ID V4 (`03`)

Using the same 4-key BLS12-381 G2 `sat` keyset (`1, 2, 4, 8`) and 1-key `auth` keyset (`1`) from the [NUT-02 V3 vectors](02-tests.md#version-3), see [NUT-02](../02.md#keyset-id-v4):

```shell
# Vector 1: sat, fee=0, HYBRID_BLS12_381_POMFRIT_UOV_128S
cipher_suite: HYBRID_BLS12_381_POMFRIT_UOV_128S
pq_key_hash:  11d0976d541bc6a439af0d0ef1a2dddb9e2d6e4c09bc8c7f53e6d61870dbbc8c
keyset_id:    030cbda30f6aa98e27af4b299e4d93c14d398d643ab22cd47f74b172c6d0257d94

# Vector 2: sat, fee=100, final_expiry=2000000000 (final_expiry uncommitted), HYBRID_BLS12_381_POMFRIT_UOV_128S
cipher_suite: HYBRID_BLS12_381_POMFRIT_UOV_128S
pq_key_hash:  11d0976d541bc6a439af0d0ef1a2dddb9e2d6e4c09bc8c7f53e6d61870dbbc8c
keyset_id:    03ea6a8c0e2edc28a2aecc459a878a0f05c76b9ded7d4d2c9ea87b1a1ad676cee7

# Vector 3: auth (amount 1 only), fee=0, HYBRID_BLS12_381_POMFRIT_UOV_128S
cipher_suite: HYBRID_BLS12_381_POMFRIT_UOV_128S
pq_key_hash:  11d0976d541bc6a439af0d0ef1a2dddb9e2d6e4c09bc8c7f53e6d61870dbbc8c
keyset_id:    03610e1854f964b331447124f7ed424df83dcc8fbec7a5268a9be06a842511e4b3
```

## PoMFRIT Commitment (`B_pq`) and Signing Target (`t`)

Using counter `0` derived for `keyset_id = 030cbda30f6aa98e27af4b299e4d93c14d398d643ab22cd47f74b172c6d0257d94` from the [NUT-13 V4 vectors](13-tests.md#version-4-hybrid-pq-derivation):

```shell
# Inputs
keyset_id: 030cbda30f6aa98e27af4b299e4d93c14d398d643ab22cd47f74b172c6d0257d94  # 33 bytes
x:         02dba03a9b45715e44744a29360dcb36393799c713b299ac6fcd50ae93385ddc45  # 33-byte Nutroot secret
r_pq:      ab567498ea7cf339f797f0a9a9ea711aab064223c9d2b4963ba3e6e428f692c6    # 32 bytes (NUT-13 type 0x04)
salt:      000102030405060708090a0b0c0d0e0f                                    # 16 bytes

# Step 1: Blinded PQ commitment (80-byte input -> 1 Keccak-f[1600] permutation)
# B_pq = SHAKE256(b"Cashu_PQ_Com_v1" || x || r_pq, 48)
B_pq:      79b7fde1bb419bb6e0909c007b13ead3f733604a7c45fd8d9fd1e538186bc67c50a4dfaa285b24899a27a9ff12afaef2

# Step 2: Partially-blind UOV signing target (121-byte input -> 1 Keccak-f[1600] permutation)
# t = SHAKE256(b"Cashu_PQ_Sign_v1" || id_bytes || u64_BE(amount) || B_pq || salt, 44)
t (amount=8): 1167d3beb2557adae2977af7da62e75b3238235da040ff60990fffa17a8038cc40989ba742019ca00f9815f8
t (amount=1): 11929af1bcec3a102a2e723f3bc7726a88d1374235e36aecaf8f90a077aa9d7873c833955c9e5968b2bc882a
```

Notice that `t (amount=8)` and `t (amount=1)` are completely independent digests even for identical `(keyset_id, B_pq, salt)`, binding the denomination under the single keyset-level `pk_pq`.

## V4 TLV Transaction Transcript

A swap on `keyset_id = 030cbda30f6aa98e27af4b299e4d93c14d398d643ab22cd47f74b172c6d0257d94` spending one 8-sat v4 proof into two 4-sat v4 outputs (see [NUT-00](../00.md#the-transaction-transcript) and [NUT-XX](../XX.md#transaction-transcript-and-nutroot-integration)).

- Input `Y`: `90f53b3088936b80ecfcc065a0746c5c1843ffd4527dbe3b9aba5a6109aed338ddc0f109511e9dfd37342aa99dd816d8`
- Input `C`: `a33dd4de26ea950060ae5c45bdc408d72aaf51ba9f4ccdeee4a040df067ca87c799a406fec88c2a328b75b290e27f7b6`
- Input `C_pq`: `SHAKE256(b"Cashu_TestVector_PoMFRIT_UOV_Proof_v1", 4400)` (`SHA256(C_pq)` = `25409ead0d1f7ea9331c8433aeb5313522a1aaef20b99ecdc42b960b3b5885ec`)
- Output 0: `amount = 4`, `B_ = b42a0bcc39598db1dca617aeea6bc367f2566636826dc961a54faae15b3b8d10afc1cb0206e70ab3b0e12c2b9478cd55`, `B_pq = 241e94e713566809a15d9860eb6d692546ab8cba7b4eb9b182a7bbb07ddd405794bc0ae83f2cb1af66254325854c1666` (counter 1)
- Output 1: `amount = 4`, `B_ = a14669f181e074cc466e2a165c47ab7db5b3939e42b349f1201874033943ef279f36476e627ab1c937e8ea6a76448fc2`, `B_pq = 5c9060d7f48f4662211c6c60ab7e84e2e1aaa761a84e97ed645510720fad740f5d3b0ff64258bdf58a63764763a121c6` (counter 2)

```json
{
  "input_0_tlv": "1100b101000108020021030cbda30f6aa98e27af4b299e4d93c14d398d643ab22cd47f74b172c6d0257d9403003090f53b3088936b80ecfcc065a0746c5c1843ffd4527dbe3b9aba5a6109aed338ddc0f109511e9dfd37342aa99dd816d8040030a33dd4de26ea950060ae5c45bdc408d72aaf51ba9f4ccdeee4a040df067ca87c799a406fec88c2a328b75b290e27f7b605002025409ead0d1f7ea9331c8433aeb5313522a1aaef20b99ecdc42b960b3b5885ec",
  "output_0_tlv": "21007e01000104020021030cbda30f6aa98e27af4b299e4d93c14d398d643ab22cd47f74b172c6d0257d94030020567b4ba980dd0c51c80919633b384c0764b30e5250c4a8b8e3957c9f4208cdee040030241e94e713566809a15d9860eb6d692546ab8cba7b4eb9b182a7bbb07ddd405794bc0ae83f2cb1af66254325854c1666",
  "output_1_tlv": "21007e01000104020021030cbda30f6aa98e27af4b299e4d93c14d398d643ab22cd47f74b172c6d0257d940300200081a8744c8f3309419a09b08f3ae7e8cdaaaaad64309b78f6fd91f61dfaf5020400305c9060d7f48f4662211c6c60ab7e84e2e1aaa761a84e97ed645510720fad740f5d3b0ff64258bdf58a63764763a121c6",
  "transaction_digest": "a15831b1e53d5e8cf84fabbfca4826ed39eaf2bca47eaac7ac3eed186582cb80",
  "input_id": "b004cc90080aa83e831c127c6b1bea66319bb96cad235901f18862052b5cc81b",
  "input_digest": "2658c58979ca1b114d2aef869e1bbca5e833f1778aad073eba6b536c3bab50f7"
}
```

## TokenV4 (`cashuB`) and NUT-22 `authB` Serialization Vectors

For readability, these serialization vectors use an illustrative 32-byte `cpq` (`0xab` repeated 32 times). With a full 4,400-byte `HYBRID_BLS12_381_POMFRIT_UOV_128S` proof, the same `cashuB` string is **6,164 characters** (4,618 CBOR bytes) and the same `authB` string is **6,252 characters** (4,685 CBOR bytes).

### TokenV4 (`cashuB`) with `"cpq"`

Mint `https://mint.test`, unit `sat`, short keyset ID `030cbda30f6aa98e`, counter `0` bearer proof (`amount = 8`):

```json
{
  "cbor_hex": "a3616d7168747470733a2f2f6d696e742e74657374617563736174617481a2616948030cbda30f6aa98e617081a56161086173784230326462613033613962343537313565343437343461323933363064636233363339333739396337313362323939616336666364353061653933333835646463343561635830a33dd4de26ea950060ae5c45bdc408d72aaf51ba9f4ccdeee4a040df067ca87c799a406fec88c2a328b75b290e27f7b6636370715820abababababababababababababababababababababababababababababababab627369a1616b582065b5b26053c8246fb68a0370ea2d197a2fbb011866b5f4929b0f6c02bb5768d3",
  "token": "cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAMMvaMPaqmOYXCBpWFhCGFzeEIwMmRiYTAzYTliNDU3MTVlNDQ3NDRhMjkzNjBkY2IzNjM5Mzc5OWM3MTNiMjk5YWM2ZmNkNTBhZTkzMzg1ZGRjNDVhY1gwoz3U3ibqlQBgrlxFvcQI1yqvUbqfTM3u5KBA3wZ8qHx5mkBv7IjCoyi3WykOJ_e2Y2NwcVggq6urq6urq6urq6urq6urq6urq6urq6urq6urq6urq6tic2mhYWtYIGW1smBTyCRvtooDcOotGXovuwEYZrX0kpsPbAK7V2jT"
}
```

### Aggregated TokenV4 (`cashuB`) with Top-Level `"pq"`

Two v4 bearer proofs (`amount = 8` counter `0` and `amount = 4` counter `1`) on `https://mint.test` omitting per-proof `"cpq"` and sharing one top-level `"pq"` (`0xcd` repeated 32 times for readability; with a realistic 6,400-byte 2-note aggregated proof, the same `cashuB` string is **9,050 characters** / 6,783 CBOR bytes):

```json
{
  "cbor_hex": "a4616d7168747470733a2f2f6d696e742e74657374617563736174617481a2616948030cbda30f6aa98e617082a46161086173784230326462613033613962343537313565343437343461323933363064636233363339333739396337313362323939616336666364353061653933333835646463343561635830a33dd4de26ea950060ae5c45bdc408d72aaf51ba9f4ccdeee4a040df067ca87c799a406fec88c2a328b75b290e27f7b6627369a1616b582065b5b26053c8246fb68a0370ea2d197a2fbb011866b5f4929b0f6c02bb5768d3a461610461737842303364346638343265393838313931306266613130646436316262643630363563326366373763393430633837666136366335323861663763663439616132373838616358308f1c7a49e0b123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef012345627369a1616b5820167589457a87ed477c03d2c0171f87ea52d3e54d14806599df6926643a4cfc786270715820cdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcd",
  "token": "cashuBpGFtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAMMvaMPaqmOYXCCpGFhCGFzeEIwMmRiYTAzYTliNDU3MTVlNDQ3NDRhMjkzNjBkY2IzNjM5Mzc5OWM3MTNiMjk5YWM2ZmNkNTBhZTkzMzg1ZGRjNDVhY1gwoz3U3ibqlQBgrlxFvcQI1yqvUbqfTM3u5KBA3wZ8qHx5mkBv7IjCoyi3WykOJ_e2YnNpoWFrWCBltbJgU8gkb7aKA3DqLRl6L7sBGGa19JKbD2wCu1do06RhYQRhc3hCMDNkNGY4NDJlOTg4MTkxMGJmYTEwZGQ2MWJiZDYwNjVjMmNmNzdjOTQwYzg3ZmE2NmM1MjhhZjdjZjQ5YWEyNzg4YWNYMI8cekngsSNFZ4mrze8BI0VniavN7wEjRWeJq83vASNFZ4mrze8BI0VniavN7wEjRWJzaaFha1ggFnWJRXqH7Ud8A9LAFx-H6lLT5U0UgGWZ32kmZDpM_HhicHFYIM3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3N"
}
```

### Aggregated 2-Input Swap TLV Transcript

Spending those two v4 proofs (`amount = 8` and `amount = 4`, both covered by `pq_proofs = [{"indices": [0, 1], "proof": SHAKE256(b"Cashu_TestVector_Aggregated_PoMFRIT_2Notes_v1", 6400)}]`, `SHA256(proof) = 8427846bfaaa911922c285153d7feb0805b7719c23a1b1a8a43a7bac31efbefe`) into one 12-sat output (`B_ = b42a0bcc39598db1dca617aeea6bc367f2566636826dc961a54faae15b3b8d10afc1cb0206e70ab3b0e12c2b9478cd55`, `B_pq = 5c9060d7f48f4662211c6c60ab7e84e2e1aaa761a84e97ed645510720fad740f5d3b0ff64258bdf58a63764763a121c6`):

```json
{
  "input_0_tlv": "1100b101000108020021030cbda30f6aa98e27af4b299e4d93c14d398d643ab22cd47f74b172c6d0257d9403003090f53b3088936b80ecfcc065a0746c5c1843ffd4527dbe3b9aba5a6109aed338ddc0f109511e9dfd37342aa99dd816d8040030a33dd4de26ea950060ae5c45bdc408d72aaf51ba9f4ccdeee4a040df067ca87c799a406fec88c2a328b75b290e27f7b60500208427846bfaaa911922c285153d7feb0805b7719c23a1b1a8a43a7bac31efbefe",
  "input_1_tlv": "1100b101000104020021030cbda30f6aa98e27af4b299e4d93c14d398d643ab22cd47f74b172c6d0257d940300308494982a38f5f8960c3f8736d51268b16765362c029394fedc9a9278b12f6135ca66cb97674b52210b06c9118c21a04a0400308f1c7a49e0b123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123450500208427846bfaaa911922c285153d7feb0805b7719c23a1b1a8a43a7bac31efbefe",
  "output_0_tlv": "21007e0100010c020021030cbda30f6aa98e27af4b299e4d93c14d398d643ab22cd47f74b172c6d0257d94030020567b4ba980dd0c51c80919633b384c0764b30e5250c4a8b8e3957c9f4208cdee0400305c9060d7f48f4662211c6c60ab7e84e2e1aaa761a84e97ed645510720fad740f5d3b0ff64258bdf58a63764763a121c6",
  "transaction_digest": "fe6a9ce6acfc5493d2fb785d734b138d05442f4ab3ea4f953135109dba13084b",
  "input_0_digest": "a5c421cc77fb96cb8d59f57814cd7d86f659f1662501c7666b3f8b9f9a8ccfca",
  "input_1_digest": "ef9136eba0fcfa7151a8682932819868b31f2bc6fa76fb58bf8956d274e08f64"
}
```

### NUT-22 `authB` CBOR BAT

Using `keyset_id = 03610e1854f964b331447124f7ed424df83dcc8fbec7a5268a9be06a842511e4b3` (`unit = auth`) and the secret & witness from [NUT-22 test vectors](22-tests.md):

```json
{
  "cbor_hex": "a56169582103610e1854f964b331447124f7ed424df83dcc8fbec7a5268a9be06a842511e4b36173582102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f961635830a33dd4de26ea950060ae5c45bdc408d72aaf51ba9f4ccdeee4a040df067ca87c799a406fec88c2a328b75b290e27f7b6636370715820abababababababababababababababababababababababababababababababab617778937b227369676e617475726573223a5b223737356664633833373434626436663962326230353161646535336364393739663561333535326362316635336331336265363934613535396566326164633666656166363962313930316134633064636532306663313762646333616532306161303737613730336162376433373066343761346334393164653630323630225d7d",
  "bat": "authBpWFpWCEDYQ4YVPlkszFEcST37UJN-D3Mj77HpSaKm-BqhCUR5LNhc1ghAvkwigGSWMMQSTRPhfidUim1MchFg2-ZsIYB8RO84Db5YWNYMKM91N4m6pUAYK5cRb3ECNcqr1G6n0zN7uSgQN8GfKh8eZpAb-yIwqMot1spDif3tmNjcHFYIKurq6urq6urq6urq6urq6urq6urq6urq6urq6urq6urYXd4k3sic2lnbmF0dXJlcyI6WyI3NzVmZGM4Mzc0NGJkNmY5YjJiMDUxYWRlNTNjZDk3OWY1YTM1NTJjYjFmNTNjMTNiZTY5NGE1NTllZjJhZGM2ZmVhZjY5YjE5MDFhNGMwZGNlMjBmYzE3YmRjM2FlMjBhYTA3N2E3MDNhYjdkMzcwZjQ3YTRjNDkxZGU2MDI2MCJdfQ"
}
```

## Rejection Cases

Implementations **MUST** reject all of the following:

- A v4 (`03`) `BlindedMessage` missing `B_pq`, or a v3 (`02`) `BlindedMessage` carrying `B_pq` (error `10003`).
- A v4 (`03`) `Proof` covered by neither `C_pq` nor an aggregated proof, or covered by both (error `10003`), or carrying `dleq`, or failing either the BLS12-381 pairing check (`10001`) or `pomfrit_verify` (`10002`).
- A `pq_proofs` entry with duplicate, out-of-range, overlapping, or non-v4 `indices` (`10003`).
- A v4 (`03`) `Proof` whose `C_pq` was generated for a different `amount` or `keyset_id` than stated in the proof (`10002`).
- A v4 (`03`) keyset whose `pq_key` in `GetKeysResponse` has `SHA256(base64url_decode(pq_key)) != pq_key_hash`, whose recomputed ID disagrees with `id`, or whose `cipher_suite` is unknown (`12004`).
- A v4 (`03`) swap/mint transaction whose `0x21` output TLV omits field `04` (`B_pq`), or whose `0x11` input TLV omits field `05` (`SHA256(C_pq)`).
- [NUT-13](../13.md) type `0x04` derivation invoked with a non-33-byte scope (e.g. short keyset ID `030cbda30f6aa98e`) or a non-`03` keyset ID.
