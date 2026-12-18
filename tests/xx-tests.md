# NUT-XX Test Vectors

## Digest

The following inputs produce the digest `D`. The proofs are taken in the order `secret_1`, `secret_2`.

```shell
k:        0279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798
secret_1: 407915bc212be61a77e3e6d2aeb4c727980bda51cd06a6afc29e2861768a7837
secret_2: fe15109314e61d7756b0f8ee0f23a624acaa3f4e042f61433c728c7057b931be
```

```shell
D: 6aea0b9b1f0521fc86f6bdf7f7a38a7e7bfbaf4686c63db5167d68144a692832
```

Swapping the order of the two secrets changes `D`:

```shell
D: f03573aa2e6af7404f8921c94d161eae682c40a6d6c60b2f7e419b18cc41cced
```

## Payment envelope

The receiver's request key `k` has the private key `01`, the payer's ephemeral key `E` has the private key `02`, both as 32-byte big-endian integers. The NIP-44 nonce is fixed to make the vector reproducible; a payer **MUST** use a random one.

```shell
k:                0279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798
E:                02c6047f9441ed7d6d3045406e95c07cd85c778e4b8cef3ca7abac09b95c709ee5
conversation key: c41c775356fd92eadc63ff5a0dc1da211b268cbea22316767095b2871ea1412d
nonce:            0000000000000000000000000000000000000000000000000000000000000001
```

The payload, serialized without whitespace (479 bytes of UTF-8):

```shell
{"id":"4840f51e","mint":"https://mint.example","unit":"sat","proofs":[{"amount":1,"id":"00882760bfa2eb41","secret":"daf4dd00a2b68a0858a80450f52c8a7d2ccf87d375e43e216e0c571f089f63e9","C":"024369d2d22a80ecf78f3937da9d5f30c1b9f74f0c32684d583cca0fa6a61cdcfc","dleq":{"e":"b31e58ac6527f34975ffab13e70a48b6d2b0d35abc4b03f0151f09ee1a9763d4","s":"8fbae004c59e754d71df67e392b6ae4e29293113ddc2ec86592a0431d16306d8","r":"a6d13fcd7a18442e6076f5e1e7c887ad5de40a019824bdfa9fe740d302e8d861"}}]}
```

It encrypts to the following `c`:

```shell
AgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABeDMcxz3u8cV6/qo6XG12GJMmLhKaj4sQPRpWf/SE3bBgJpUGHw2a/6gtAixf09jiBJZaz8jluLPPoVILU4T3OXo1qxM20uZ8dKMublQ+5e4oMd12e2qMxt+NXoANy0gB9ciNdPsLrxvBQBjWIwCYpZF8K4phyhgfN6YdN06M7w3EzkdzDTV3xuzG4aAqxWm+jjXzBZk8+aeq/FeZLd2Qm41SUHFGQH7wOXsouNg3EeeyKTNsoUn8nfLox+Z9McGr+Zqybi10dGosIqxm47lXirZvNbctMpLykRlH86GVP7D+VMyut34HNZKt9olwcNFfNgQ22EHubr7oNUn2IphYPPQD4rQlZrwpGAL8wRVHJ0dllPTVqb5zRBwL7ZS35u3JwaIFXAIc7tgI4Mv7npHD0HcFEZpU3e0xKGZb7UW92SkETo7e5PMCTlUJGLq6PBE9C+xSgGXCWMwEjo+B2ZQM6iXQa7+65uSoy7MSf6xTsris0NaJicBaHTrbLTEtXRqtHuBjwTm70HN2EHnJ8RFhmjp+0Q1NsBSwPIlJQqY9jYFuJqK1Bo0bFJF9A9fUkTDi1a3LSiTw1W8BE4DiFw9/YrBfH7n/OHVqSXkKvbnw1jkG7Z/PO/oIbYkUN1iiVGP+i+Zp8aYox81otye1Vk7OdEdhhsFv5nxzN/gnDag/vMvYWl+04otnTS63/3xU66LPkkjqdfnnPOjstRM5sFpRiRIs
```

Decrypting `c` with the private key of `k` and `E` returns the payload. The digest `D` of this payment, which evidence sent with it would commit to, is:

```shell
D: f264763317b9c5957603cc01fd8be5c47da130862c7879020a514dca86d80fbe
```

## NUT-26 encoding

The following `att` option:

```json
{
  "k": "0279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798",
  "f": ["android-rkp", "apple-appattest"],
  "exp": 1800000000,
  "mx": 5000
}
```

is encoded as the top-level TLV:

```shell
0c005a0100210279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f8179802000b616e64726f69642d726b7002000f6170706c652d617070617474657374030008000000006b49d2000400080000000000001388
```

## apple-appattest

The enrollment digest `A` is a constant:

```shell
A: 429506b9910b7dfda90478363ce1c3a41630cf7ecc5a0cbadf5b2c18baf06e48
```
