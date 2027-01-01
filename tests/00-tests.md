# NUT-00 Test Vectors

Each vector is an independent exchange against fresh mint state.

## BDHKE round-trip

Test vector for `hash_to_curve`, blinding `B_ = Y + r*G`, blind signing `C_ = a*B_` with its DLEQ proof, and unblinding `C = C_ - r*K` (see [BDHKE](../00.md#blind-diffie-hellman-key-exchange-bdhke)). The mint key is the amount `1` key of keyset `02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871` ([NUT-02 vector 1](02-tests.md#vector-1)).

```shell
secret: 0279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798 # 33 bytes, the key of k = 1
r: 0000000000000000000000000000000000000000000000000000000000000003 # blinding factor
a: 0000000000000000000000000000000000000000000000000000000000000007 # mint private key
Y: 0230848d48aa8bbcd7d53e73b242a52d9471cfcd012da717dcfbecb23b07a5a0ab
K: 025cbdf0646e5db4eaa398f365f2ea7a0e3d419b7e0330e39ce92bddedcac4f9bc
B_: 03d2a30953470794b541adb5a82e0d927c3bb3347d9f3a06e5805e8262081ef32e
C_: 03db343b2009605aed9b93af919b3f30b9f718fbb31ce3986e3ed3e45a09262ad7
e: d408ad5f48e6e7a062231ea6d099507fd4d9d15d28004e7b432916b4426fbaa7
s: 3d95314be677c1edc8f1b9a8777ff4982d237991e08354cf5f301ec7fd665b46
C: 023365d35f92bb9b860f6e9cb2c8c86e05c4ebb47656445d41f3430e0b10bb1dc4
```

`Y = hash_to_curve(secret)` over the secret's [decoded 33 bytes](../00.md#secret-bytes), `K = a*G`, and `C == a*Y`. `e` and `s` are the [DLEQ proof](../00.md#dleq-proof) under the deterministic nonce (`ctr = 0`).

The same proof as a bearer token that carries its DLEQ proof (`d` holds `e`, `s` and `r`, `si.k` is `k`). A holder rebuilds `B_` and `C_` from `C` and `r`, and the proof verifies:

```
cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAKuZY3oUO22YXCBpWFhAWFzeEIwMjc5YmU2NjdlZjlkY2JiYWM1NWEwNjI5NWNlODcwYjA3MDI5YmZjZGIyZGNlMjhkOTU5ZjI4MTViMTZmODE3OThhY1ghAjNl01-Su5uGD26cssjIbgXE67R2VkRdQfNDDgsQux3EYWSjYWVYINQIrV9I5uegYiMeptCZUH_U2dFdKABOe0MpFrRCb7qnYXNYID2VMUvmd8HtyPG5qHd_9JgtI3mR4INUz18wHsf9ZltGYXJYIAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADYnNpoWFrWCAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQ
```

The same token with the last bit of `s` flipped (`s` = `3d95314be677c1edc8f1b9a8777ff4982d237991e08354cf5f301ec7fd665b47`). Its DLEQ proof does not verify, and a wallet **MUST** reject it:

```
cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAKuZY3oUO22YXCBpWFhAWFzeEIwMjc5YmU2NjdlZjlkY2JiYWM1NWEwNjI5NWNlODcwYjA3MDI5YmZjZGIyZGNlMjhkOTU5ZjI4MTViMTZmODE3OThhY1ghAjNl01-Su5uGD26cssjIbgXE67R2VkRdQfNDDgsQux3EYWSjYWVYINQIrV9I5uegYiMeptCZUH_U2dFdKABOe0MpFrRCb7qnYXNYID2VMUvmd8HtyPG5qHd_9JgtI3mR4INUz18wHsf9ZltHYXJYIAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADYnNpoWFrWCAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQ
```

The first token with `r` replaced by `r + n` (`fffffffffffffffffffffffffffffffebaaedce6af48a03bbfd25e8cd0364144`): the same blinding factor modulo `n`, but outside `[1, n-1]`. Its DLEQ proof does not verify, and a wallet **MUST** reject it:

```
cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAKuZY3oUO22YXCBpWFhAWFzeEIwMjc5YmU2NjdlZjlkY2JiYWM1NWEwNjI5NWNlODcwYjA3MDI5YmZjZGIyZGNlMjhkOTU5ZjI4MTViMTZmODE3OThhY1ghAjNl01-Su5uGD26cssjIbgXE67R2VkRdQfNDDgsQux3EYWSjYWVYINQIrV9I5uegYiMeptCZUH_U2dFdKABOe0MpFrRCb7qnYXNYID2VMUvmd8HtyPG5qHd_9JgtI3mR4INUz18wHsf9ZltGYXJYIP____________________66rtzmr0igO7_SXozQNkFEYnNpoWFrWCAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQ
```

## V4 tokens with spend info

One 8-sat proof per token, mint `https://mint.test`, unit `sat`, keyset id `02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871`. Each shape's `C` is its own proof's signature.

Tokens use the short keyset id form. Each shape decodes to the stated `spend_info` fields and re-encodes to the same string.

Bearer (`si.k`, secret is the bare key of `k`):

```json
{
  "secret": "03f4756ca9ec4ec4666358a0b80e2111128404653b821b660129bca3cc84965ea8",
  "C": "0284f2a8f12fa666bd8235ab1844439b2ab651e5ec335642dc91e6d50bcb3498bd",
  "spend_info": {
    "k": "d7a8ee8c26ff0225bbc8812a810cd93b02de778838a052578009f95a32ce7573"
  },
  "token": "cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAKuZY3oUO22YXCBpGFhCGFzeEIwM2Y0NzU2Y2E5ZWM0ZWM0NjY2MzU4YTBiODBlMjExMTEyODQwNDY1M2I4MjFiNjYwMTI5YmNhM2NjODQ5NjVlYThhY1ghAoTyqPEvpma9gjWrGERDmyq2UeXsM1ZC3JHm1QvLNJi9YnNpoWFrWCDXqO6MJv8CJbvIgSqBDNk7At53iDigUleACflaMs51cw"
}
```

Receiver-keyed, no conditions (`si.e` only):

```json
{
  "secret": "03a3e12cc077e5605f36441046f50c114fcc883b079a34028bed66732e3a419e51",
  "C": "02ede6eab4d4412dfe6f588688fa87ddc4e5ddeeda9e3c46b9b4518acd23359f5e",
  "spend_info": {
    "E": "022f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4"
  },
  "token": "cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAKuZY3oUO22YXCBpGFhCGFzeEIwM2EzZTEyY2MwNzdlNTYwNWYzNjQ0MTA0NmY1MGMxMTRmY2M4ODNiMDc5YTM0MDI4YmVkNjY3MzJlM2E0MTllNTFhY1ghAu3m6rTUQS3-b1iGiPqH3cTl3e7anjxGubRRis0jNZ9eYnNpoWFlWCECL4veTRoHIJNVtKclClxRKOiLhL3cYZq3y6jVabJA7-Q"
}
```

Receiver-keyed with a disclosed tree (`si.e` + `si.t`; the receiver derives `K` from `E`):

```json
{
  "secret": "02d310a4d661e3158e7d360617e739d6bacbf015431b24a43168db0ab99ef8f828",
  "C": "031bc353588d9ca23d652c91586332afa973c17c2ad13b48c9e4199dacb382ee63",
  "spend_info": {
    "E": "022f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4",
    "tree": [
      "00020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be80"
    ]
  },
  "token": "cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAKuZY3oUO22YXCBpGFhCGFzeEIwMmQzMTBhNGQ2NjFlMzE1OGU3ZDM2MDYxN2U3MzlkNmJhY2JmMDE1NDMxYjI0YTQzMTY4ZGIwYWI5OWVmOGY4MjhhY1ghAxvDU1iNnKI9ZSyRWGMyr6lzwXwq0TtIyeQZnayzgu5jYnNpomFlWCECL4veTRoHIJNVtKclClxRKOiLhL3cYZq3y6jVabJA7-RhdIFYMQACAgABAQQAIQLkk9vxwQ2A81geSQSTCxQEzGwTkA7gdYR0-pSr6MTNEwYABGijvoA"
}
```

A disclosed tree with an explicit internal key (`si.i` + `si.t`; no key handed over, the third-party-signer shape):

```json
{
  "secret": "02d310a4d661e3158e7d360617e739d6bacbf015431b24a43168db0ab99ef8f828",
  "C": "031bc353588d9ca23d652c91586332afa973c17c2ad13b48c9e4199dacb382ee63",
  "spend_info": {
    "K": "03a3e12cc077e5605f36441046f50c114fcc883b079a34028bed66732e3a419e51",
    "tree": [
      "00020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be80"
    ]
  },
  "token": "cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAKuZY3oUO22YXCBpGFhCGFzeEIwMmQzMTBhNGQ2NjFlMzE1OGU3ZDM2MDYxN2U3MzlkNmJhY2JmMDE1NDMxYjI0YTQzMTY4ZGIwYWI5OWVmOGY4MjhhY1ghAxvDU1iNnKI9ZSyRWGMyr6lzwXwq0TtIyeQZnayzgu5jYnNpomFpWCEDo-EswHflYF82RBBG9QwRT8yIOweaNAKL7WZzLjpBnlFhdIFYMQACAgABAQQAIQLkk9vxwQ2A81geSQSTCxQEzGwTkA7gdYR0-pSr6MTNEwYABGijvoA"
}
```

Script-only (`si.i` + `si.u` + `si.t`). `u` is fixed for a stable vector; a real send uses a fresh one per proof.

```json
{
  "secret": "02fd624911903c21f1d6f7eb109187ef34c0db83490977a990119c75604fcd9186",
  "C": "0282cfcd6eef3ce3aa78128c30d292e7b9f3e9a42999ab62f29a813f5a68e893fb",
  "spend_info": {
    "K": "038e410e1132178660579000d092bdb20d0dec92dce4acf2dc536dd901355c844e",
    "u": "67fd4bb51a72a479f007b34037ca6f471877c6ff07b9435c9d3d76f78850fe60",
    "tree": [
      "00020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be80"
    ]
  },
  "token": "cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAKuZY3oUO22YXCBpGFhCGFzeEIwMmZkNjI0OTExOTAzYzIxZjFkNmY3ZWIxMDkxODdlZjM0YzBkYjgzNDkwOTc3YTk5MDExOWM3NTYwNGZjZDkxODZhY1ghAoLPzW7vPOOqeBKMMNKS57nz6aQpmati8pqBP1po6JP7YnNpo2FpWCEDjkEOETIXhmBXkADQkr2yDQ3sktzkrPLcU23ZATVchE5hdVggZ_1LtRpypHnwB7NAN8pvRxh3xv8HuUNcnT1294hQ_mBhdIFYMQACAgABAQQAIQLkk9vxwQ2A81geSQSTCxQEzGwTkA7gdYR0-pSr6MTNEwYABGijvoA"
}
```

## Transaction transcripts

`input_digest` is [`tagged_hash`](../00.md#tagged-hashes) under `Cashu_TransactionInput`, with `SHA256("Cashu_TransactionInput")` = `4996fee585f625e6a33865ce975efc32c42d2b1b95328385ce45f5209a16e9ec`. Signatures use BIP-340 with auxiliary randomness fixed to 32 zero bytes; verifiers **MUST** accept any valid signature. Keyset `02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871`, [NUT-02](02-tests.md#version-3) V3 vector 1, whose mint scalars are `7`, `13`, `29` and `71` for amounts `1`, `2`, `4` and `8`. Proofs use [NUT-13 V3](13-tests.md) counter `0`, and `1` in the multi-input vector. `digest` is the transaction digest. A blinded output's container carries `SHA256(B_)`, so a request shows `B_` where its transcript shows the hash.

**Swap.** A `PostSwapRequest` ([NUT-03](../03.md)) spending one 8-sat proof into two 4-sat outputs:

```json
{
  "inputs": [
    {
      "amount": 8,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "secret": "03f4756ca9ec4ec4666358a0b80e2111128404653b821b660129bca3cc84965ea8",
      "C": "0284f2a8f12fa666bd8235ab1844439b2ab651e5ec335642dc91e6d50bcb3498bd"
    }
  ],
  "outputs": [
    {
      "amount": 4,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "B_": "02e68f07f532bd4322d8bde2acf6098bab5f227af44dcc8e2d5c3130158c626d3d"
    },
    {
      "amount": 4,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "B_": "02c4a71e7b9af699bc4acd0825c2108f025b738013f71534f8d2e7af0962bb6b1c"
    }
  ]
}
```

serializes to the following transcript and digest:

```json
{
  "transcript": "1100700100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f4087103002102db7b60481674741f693d7d397233d2dabe4e653992c06d84dd35b847657b313c0400210284f2a8f12fa666bd8235ab1844439b2ab651e5ec335642dc91e6d50bcb3498bd21004b0100010402002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871030020b03915f44903b7cb0e51e767737f547542fbc88c0815593971414c06039d38c721004b0100010402002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871030020357165cbf1f63a985928524bc5a268612fe8f7b123c6985def535179e7314f90",
  "digest": "d4c85513184fe493d5d26f9992fca865f9774947aaf18eb6fb624b9bae10c8bb",
  "input_id": "1e702307b99e60dd0063ad74e82e2284e72958bb3dd3712782cedef85d8688af",
  "input_digest": "c3c4344eec78bb9f4ed638ab5eb05667c63aeae05f0625b784cf86fb9787d79b"
}
```

and the input's key-path witness over its `input_digest` is:

```json
{
  "signatures": [
    "341fb0c5ce85becc3ce981ccc4ec398d5a64e650fa0ee31fb5b5b7d8a27883989d4cacb6433bd50b233c0769198ebc4546687a3f3a47729bcb3a48d2a0ad38a8"
  ]
}
```

The same witness with a member the verifier does not recognize, or with a `null` member, **MUST** be rejected:

```json
{
  "unknown_member": "{\"signatures\":[\"341fb0c5ce85becc3ce981ccc4ec398d5a64e650fa0ee31fb5b5b7d8a27883989d4cacb6433bd50b233c0769198ebc4546687a3f3a47729bcb3a48d2a0ad38a8\"],\"memo\":\"x\"}",
  "null_member": "{\"signatures\":[\"341fb0c5ce85becc3ce981ccc4ec398d5a64e650fa0ee31fb5b5b7d8a27883989d4cacb6433bd50b233c0769198ebc4546687a3f3a47729bcb3a48d2a0ad38a8\"],\"leaf\":null}"
}
```

**Multiple proof inputs.** The swap above plus a second proof (the [NUT-13 V3](13-tests.md) counter `1` secret), with outputs of `8` and `4`:

```json
{
  "amount": 4,
  "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
  "secret": "039a30b03fb6b43a511aa718c71aae285ba0ae280567f9e124d1f2fb887bbba64a",
  "C": "02a75b3f4b95b6a07da39a6dbbff303a6624147d1e83e0790baeb9dd4410e06fce"
}
```

The transaction and per-input digests, with each proof's key-path signature:

```json
{
  "digest": "1b408c32a541b748affa15177ed842661b60924c11c4193becd95d30d02b28e9",
  "inputs": [
    {
      "input_id": "1e702307b99e60dd0063ad74e82e2284e72958bb3dd3712782cedef85d8688af",
      "input_digest": "d24cc5a6d5dd782d0426d4967d54aa97d0b404db34f65f8c9f6990879e5f1c15",
      "signature": "62da8d404c10af0887c528e3e509f31d4727c60dd83ad1cdd339de4e1257ab1e91ce32498b5adfe9fedcbbfe4a0197f7f8f3569b8a979374ef814eb263233cd8"
    },
    {
      "input_id": "3477e4a5f2e8ab58d42308270dc1ec6590d6281bac6f7aa10b03ae6bd404fd93",
      "input_digest": "20f20d95debf6282b5e1d66967306e717553bff779dc76849533dca57b6c5191",
      "signature": "82df398c7fc0c2cddf05c85585effd015b7bb85524f3f34e84557833cc6c01005e33e76b5cb274859d04b60ce84c78e72d06e2e80e08571f83c168898fdbbe66"
    }
  ]
}
```

Each signature **MUST** verify only against its corresponding `input_digest`; neither signs the shared `digest`.

**Mixed keysets.** The swap's v3 input joined by a pre-v3 input on keyset `00456a94ab4e1c46` (a v0 id), paying two outputs of `8` and `2` on the v3 keyset:

```json
{
  "inputs": [
    {
      "amount": 8,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "secret": "03f4756ca9ec4ec4666358a0b80e2111128404653b821b660129bca3cc84965ea8",
      "C": "0284f2a8f12fa666bd8235ab1844439b2ab651e5ec335642dc91e6d50bcb3498bd"
    },
    {
      "amount": 2,
      "id": "00456a94ab4e1c46",
      "secret": "d341ee4871f1f889041e63cf0d3823c713eea6aff01e80f1719f08f9e5be98f6",
      "C": "02a9acc1e48c25eeeb9289b5031cc57da9fe72f3fe2861d264bdc074209b107ba2"
    }
  ],
  "outputs": [
    {
      "amount": 8,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "B_": "02e68f07f532bd4322d8bde2acf6098bab5f227af44dcc8e2d5c3130158c626d3d"
    },
    {
      "amount": 2,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "B_": "02c4a71e7b9af699bc4acd0825c2108f025b738013f71534f8d2e7af0962bb6b1c"
    }
  ]
}
```

Each input's `Y` and container record, then the transcript and digests. Only the v3 input signs an input digest; the pre-v3 input's `input_id` is listed only to check the container bytes:

```json
{
  "inputs": [
    {
      "Y": "02db7b60481674741f693d7d397233d2dabe4e653992c06d84dd35b847657b313c",
      "container": "1100700100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f4087103002102db7b60481674741f693d7d397233d2dabe4e653992c06d84dd35b847657b313c0400210284f2a8f12fa666bd8235ab1844439b2ab651e5ec335642dc91e6d50bcb3498bd",
      "input_id": "1e702307b99e60dd0063ad74e82e2284e72958bb3dd3712782cedef85d8688af",
      "input_digest": "5a2dcca7bdf28d4ba4f4c2afab4052d00884fd91fab34c708c390139cb6a148d",
      "signature": "6b02917ce9e6ce1200a8fe37477e4096ec360f05a459e9b48b25c7da4fe910b4ea1121235b90db0d9b18eb3c1664f2e8e564a8346c689efd209afcc3c10d3306"
    },
    {
      "Y": "029ef117210f475254efd911de93a9d22d471e356f5b1e3f00df8c24bbb37bd3ae",
      "container": "1100570100010202000800456a94ab4e1c46030021029ef117210f475254efd911de93a9d22d471e356f5b1e3f00df8c24bbb37bd3ae04002102a9acc1e48c25eeeb9289b5031cc57da9fe72f3fe2861d264bdc074209b107ba2",
      "input_id": "efbdd5d14874cb021fc962d93a9848553ca65ae101e9b57f6678aa37ffe1ebd9"
    }
  ],
  "transcript": "1100700100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f4087103002102db7b60481674741f693d7d397233d2dabe4e653992c06d84dd35b847657b313c0400210284f2a8f12fa666bd8235ab1844439b2ab651e5ec335642dc91e6d50bcb3498bd1100570100010202000800456a94ab4e1c46030021029ef117210f475254efd911de93a9d22d471e356f5b1e3f00df8c24bbb37bd3ae04002102a9acc1e48c25eeeb9289b5031cc57da9fe72f3fe2861d264bdc074209b107ba221004b0100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871030020b03915f44903b7cb0e51e767737f547542fbc88c0815593971414c06039d38c721004b0100010202002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871030020357165cbf1f63a985928524bc5a268612fe8f7b123c6985def535179e7314f90",
  "digest": "ef1e58c9ea91a491d0ae5b5a6715fbc4a6dbe2c8bad9e6194fc0c076686ddcf7"
}
```

An output on the pre-v3 keyset hashes its 33-byte `B_`: for the 2-sat output with `B_` `033b1a9737a40cc3fd9b6af4b723632b76a67a36782596304612a6c2bfb5197e6d` ([legacy test 1](../legacy/tests/00-tests.md#blinded-messages)), the hash is `7ae916d2f757e0a11b21f273068e83839e4e0c70f72b1a8ad312fc6da40eb169` and the container `2100320100010202000800456a94ab4e1c460300207ae916d2f757e0a11b21f273068e83839e4e0c70f72b1a8ad312fc6da40eb169`.

**Mint.** Mint quote `quote-mint-0001` (amount 8, none issued) with one 8-sat output, locked to `0292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d209812` (private key `8140af6b627ddf38f9148c7266dca12d396de9266859648df699727c5b205a99`):

```json
{
  "outputs": [
    {
      "amount": 8,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "B_": "02e68f07f532bd4322d8bde2acf6098bab5f227af44dcc8e2d5c3130158c626d3d"
    }
  ]
}
```

```json
{
  "transcript": "12003d0100010802000f71756f74652d6d696e742d303030310300210292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d20981204000021004b0100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871030020b03915f44903b7cb0e51e767737f547542fbc88c0815593971414c06039d38c7",
  "digest": "34e9b34045a4b88bfad3b2fe705a5eff6ddee3568ebae1860e9e4c44434e4b3c",
  "input_id": "d294012dd54976b05eb3e36eb218b9a6d66b19d79ec122944a35b99b8ddd8839",
  "input_digest": "5d36f2dacab0b9f2b41cc03844a05cf8242b3b2721ffc8ec2651ff6f1ab9c7e5"
}
```

**Partial mint.** Issuing 4 against 8-sat mint quote `quote-mint-0004` with 3 already issued, with one 4-sat output:

```
12 003e | 01 0001 04 | 02 000f 71756f...303034 | 03 0021 029290...209812 | 04 0001 03
```

```json
{
  "transcript": "12003e0100010402000f71756f74652d6d696e742d303030340300210292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d2098120400010321004b0100010402002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871030020b03915f44903b7cb0e51e767737f547542fbc88c0815593971414c06039d38c7",
  "digest": "a3948b130d84b604da7496fd1a63074df884790edcfe124cf3845cb6d25444fb",
  "lock_pubkey": "0292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d209812",
  "input_id": "c2e4168d079d7ccc6c9fc80c480e75a255282ec41e660afad42cf743c95f14e3",
  "input_digest": "47e8397abf3d9591c9172472757be1e7ebd05a559dfd1996696397e9947f0dd8",
  "signature": "e7fd4482a77e6a8640553bc2959ea200980d8161b5106b39eb33dac031dfd06ec8cbd7d3466538334157e35748427c9f1f80e3ef7c8fe537fa2953ffc19c9853"
}
```

The signature **MUST NOT** verify over a transcript that commits amount `8` or `issued` `0`. The mint's blind signature on the output:

```json
{
  "signatures": [
    {
      "amount": 4,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "C_": "0393fc9b0eadd5af9cda818390655e51e7bdf6d57c3f637d1dbb7013a23eceef84",
      "dleq": {
        "e": "e0337371b4a9add1026da4a93a4cb9d5d03f080c89b66c9d2a3474f41bd5ea06",
        "s": "50e58d1a57fffba32698979f578149aa727c49e5a78a637e70e263bfb3b49568"
      }
    }
  ]
}
```

**Serialized quote witnesses.** A mint request's `signature` also accepts a serialized [witness](../00.md#witnesses). The partial mint's signature as a key-path witness:

```json
{
  "signature": "{\"signatures\":[\"e7fd4482a77e6a8640553bc2959ea200980d8161b5106b39eb33dac031dfd06ec8cbd7d3466538334157e35748427c9f1f80e3ef7c8fe537fa2953ffc19c9853\"]}"
}
```

The mint vector with its quote locked to a script-only key, spent by a script-path witness over its [script digest](../10.md#script-path):

```json
{
  "lock_pubkey": "034b15129a9c665f37fbe9f6c80a7fe6ec0c809f34edde98d298aff94a1e8af276",
  "transcript": "12003d0100010802000f71756f74652d6d696e742d30303031030021034b15129a9c665f37fbe9f6c80a7fe6ec0c809f34edde98d298aff94a1e8af27604000021004b0100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871030020b03915f44903b7cb0e51e767737f547542fbc88c0815593971414c06039d38c7",
  "digest": "223692247d705b4341789340feb61ef0505ba9300c5ef4857bda3dc35e76c0f6",
  "input_id": "a639745001afaad8964370e8ddc1406bbf14d478c6d56819f188c9b10392fe45",
  "input_digest": "9f3e3a6d698a7a87171a88031ea37f236334c780be24acfbbdd28309d8214218",
  "script_digest": "a9879b61b3f1f065c5866edd7fa486e38992a121615f9c7ca0f31bf9c9ac6288",
  "signature": "{\"leaf\":\"00010200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9\",\"control\":{\"K\":\"028edfebd6fdea3e1d89359af20868a2e76315b36cdb1a79de497a1757ca7bd407\",\"path\":[]},\"signatures\":[\"fedb69406ffae3581549b443e00b9fb1d8ad76087c766ca622b350df28c117de6fa4ad5f6aa9a04dcadd5519b9d211d34255ec9fa11bbfe0ed694b1e8d00efe5\"]}"
}
```

The same key's signature over `input_digest` instead of `script_digest` **MUST NOT** verify on the script path:

```json
{
  "signature": "{\"leaf\":\"00010200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9\",\"control\":{\"K\":\"028edfebd6fdea3e1d89359af20868a2e76315b36cdb1a79de497a1757ca7bd407\",\"path\":[]},\"signatures\":[\"06305f8b2a063990407dc758555a18c1e01b8c28c3546f2a58664929d1b628be918360dbbad03e28bcaa015c1cb13766e8bb06c69b588c960d48e702d02afd7d\"]}"
}
```

**Batched mint.** A [NUT-29](../29.md) batch of `quote-mint-0002` and `quote-mint-0003` with `quote_amounts` of `[5, 3]` and the mint vector's 8-sat output:

```
12 003d | 01 0001 05 | 02 000f 71756f...303032 | 03 0021 029290...209812 | 04 0000
12 003d | 01 0001 03 | 02 000f 71756f...303033 | 03 0021 02b357...99615d | 04 0000
```

```json
{
  "transcript": "12003d0100010502000f71756f74652d6d696e742d303030320300210292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d20981204000012003d0100010302000f71756f74652d6d696e742d3030303303002102b357c1ec7bdd73e4ede25d68619ee607c632409e89bcc518a82370b3f499615d04000021004b0100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871030020b03915f44903b7cb0e51e767737f547542fbc88c0815593971414c06039d38c7",
  "digest": "d66aa381b2cd123c12e5112d7f834301fcf2fec1e1a94bb139100f70e04e0bf2",
  "inputs": [
    {
      "quote_id": "quote-mint-0002",
      "lock_pubkey": "0292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d209812",
      "input_id": "8c7f916779dfba1b7ea2e0d3e69d1ee7eed1895af2891406fe8bdb7fbe0f39aa",
      "input_digest": "e95260ffc6afce73e595878b418405298bf42346ed606db272104df6bc1b6372",
      "signature": "46988bc450173462c5e2f873804c8df11312b0525c13ca1ddc5a7c622930e1f28c3297cd70c2c2ba6437872bd5b0ce5a2d4f39ef997af1c3ea4f0a1a4ea62ea9"
    },
    {
      "quote_id": "quote-mint-0003",
      "lock_pubkey": "02b357c1ec7bdd73e4ede25d68619ee607c632409e89bcc518a82370b3f499615d",
      "input_id": "f7a60306c44e910fd5dea355541c4a4bb251220690688279bf08e7d19b3e9e45",
      "input_digest": "319d2c6467cc3ef9005b1eca1f4000a6361fe7c7957c5d8ec637b66bbb1b15e7",
      "signature": "ae12f4ba1941f776a28c1ada8c472e1858016a01b1f07e36b7b81c78c40c919d7adfe3fc6616a0e542944b6ef106918b887b293ab9d98b0d815e29ed88c55f37"
    }
  ]
}
```

**Melt.** Paying melt quote `quote-melt-0001` (amount 8, fee reserve 0, no change outputs) with the swap's 8-sat proof:

```json
{
  "transcript": "1100700100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f4087103002102db7b60481674741f693d7d397233d2dabe4e653992c06d84dd35b847657b313c0400210284f2a8f12fa666bd8235ab1844439b2ab651e5ec335642dc91e6d50bcb3498bd2200160100010802000f71756f74652d6d656c742d30303031",
  "digest": "27bffed7a16fe0774dc00923a9e4d2622639ecba013c2fea6585030f426c4805",
  "input_id": "1e702307b99e60dd0063ad74e82e2284e72958bb3dd3712782cedef85d8688af",
  "input_digest": "30f7f2dab25f181a9772fbbb6bd8873133dbf537c5d0a08cf1a4fb991d844233"
}
```

The melt shares the swap's `input_id` but not its `input_digest`, so neither witness verifies in the other transaction.

**Melt with change.** Paying melt quote `quote-melt-0002` (amount 5, fee reserve 3) with the swap's 8-sat proof and two [NUT-08](../08.md) blank outputs (amount 0) carrying the swap's two `B_`. The melt quote output commits `8`, the amount plus the fee reserve. The blank outputs precede the melt quote in the transcript, and each zero amount encodes as `010000`:

```json
{
  "transcript": "1100700100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f4087103002102db7b60481674741f693d7d397233d2dabe4e653992c06d84dd35b847657b313c0400210284f2a8f12fa666bd8235ab1844439b2ab651e5ec335642dc91e6d50bcb3498bd21004a01000002002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871030020b03915f44903b7cb0e51e767737f547542fbc88c0815593971414c06039d38c721004a01000002002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871030020357165cbf1f63a985928524bc5a268612fe8f7b123c6985def535179e7314f902200160100010802000f71756f74652d6d656c742d30303032",
  "digest": "7fe46515a24f173814352dc5aa62dab44d462c02d2de7795fbefdc282c17627a",
  "input_id": "1e702307b99e60dd0063ad74e82e2284e72958bb3dd3712782cedef85d8688af",
  "input_digest": "7d0eacec17d4a920ec8cf341712fa75927fbc82cedbf23ded999f9af88e0f2bc"
}
```

and the input's key-path witness over its `input_digest` is:

```json
{
  "signatures": [
    "5ea73e180fd413e8465e82d3cbd533c3a7b042a2ca7a4d18f52213197df6c628ec7b092524d0b295c6a40a73f4979ad14ec17f39a9481dab2279ff65581cfb36"
  ]
}
```

The payment costs no fee, so the mint returns the 3-sat reserve as change on the blank outputs, in order:

```json
{
  "change": [
    {
      "amount": 1,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "C_": "03405e32a6824bed5a463c80e892be532fbe16e6298e92e1c7c82d0a9262038c84",
      "dleq": {
        "e": "082f346d1caac98bf9de57ddef19fdb177de45df32515ec548ddfcf3e30fdd7b",
        "s": "4d4cf1b8016f541435de1e43c05a6c504b2d0f3f9ea06c0811abf69cb37fd6ec"
      }
    },
    {
      "amount": 2,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "C_": "037527728f15b31650d50a3b7110be6d7d077272b771d24f4256a20f5cb901a555",
      "dleq": {
        "e": "2c3a8e42cdd12bac1badc515065caff42cf1774d28247c74e64b106523d7a9c3",
        "s": "6b3abfb6d29844f4c83ea8b1d0f2fda1195e97587624cc79ece8cc0caa155536"
      }
    }
  ]
}
```

**Melt with fee options.** Paying melt quote `quote-melt-0003` (amount 5) with the swap's 8-sat proof and no change outputs. The quote offers two [NUT-30](../30.md) fee options with the same reserve:

```json
[
  {
    "fee_index": 0,
    "fee_reserve": 3,
    "estimated_blocks": 1
  },
  {
    "fee_index": 1,
    "fee_reserve": 3,
    "estimated_blocks": 6
  }
]
```

Both selections commit amount `8`, so only the fee index field tells them apart. Selecting `fee_index` `0`, which encodes as `030000`:

```
22 0019 | 01 0001 08 | 02 000f 71756f...303033 | 03 0000
```

```json
{
  "transcript": "1100700100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f4087103002102db7b60481674741f693d7d397233d2dabe4e653992c06d84dd35b847657b313c0400210284f2a8f12fa666bd8235ab1844439b2ab651e5ec335642dc91e6d50bcb3498bd2200190100010802000f71756f74652d6d656c742d30303033030000",
  "digest": "899837f2cef528a35001345f3306d62521e8782cf3d9e1346d4c48a737a64782",
  "input_id": "1e702307b99e60dd0063ad74e82e2284e72958bb3dd3712782cedef85d8688af",
  "input_digest": "7a914ab53422772a2fa15e83eda1ce89220e545dc7c7995fdc1da8b5512ac12b"
}
```

Selecting `fee_index` `1`:

```
22 001a | 01 0001 08 | 02 000f 71756f...303033 | 03 0001 01
```

```json
{
  "transcript": "1100700100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f4087103002102db7b60481674741f693d7d397233d2dabe4e653992c06d84dd35b847657b313c0400210284f2a8f12fa666bd8235ab1844439b2ab651e5ec335642dc91e6d50bcb3498bd22001a0100010802000f71756f74652d6d656c742d3030303303000101",
  "digest": "7a6c8b000eaf3b3d65bf83b03ac9b555ab762bfb65a849cc0e851869f1737bcf",
  "input_id": "1e702307b99e60dd0063ad74e82e2284e72958bb3dd3712782cedef85d8688af",
  "input_digest": "6e8308d50a69783e5506eb830f267495bda984b047ba444fce87e5bc57dc76a3"
}
```
