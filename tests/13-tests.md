# NUT-13 Test vectors

## Version 3: Secret derivation

Using [NUT-13](../13.md#v3-message) derivation procedure for V3 with the following inputs, the seed given as its 64 bytes rather than a mnemonic:

```json
{
  "seed_hex": "6e757431332076332074657374207365656400000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  "keyset_id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871"
}
```

The values derived for counters `0` to `3` are:

```json
[
  {
    "counter": 0,
    "secret_key": "d7a8ee8c26ff0225bbc8812a810cd93b02de778838a052578009f95a32ce7573",
    "secret": "03f4756ca9ec4ec4666358a0b80e2111128404653b821b660129bca3cc84965ea8",
    "blinding_factor": "66d8868dc137ebee82b35ce7967eac254d8c77be903b426fc5bb5858dc2fb929",
    "nums_offset": "67fd4bb51a72a479f007b34037ca6f471877c6ff07b9435c9d3d76f78850fe60",
    "Y": "0267cfdcab0c4a7e6153f319f845717c8af6505b1d2893857a1cad7c7a7b4a51fe"
  },
  {
    "counter": 1,
    "secret_key": "db0fee121da642793ccc4733908029e4fb46a887e37fdf296db2083d41b8935e",
    "secret": "039a30b03fb6b43a511aa718c71aae285ba0ae280567f9e124d1f2fb887bbba64a",
    "blinding_factor": "696fdf95bf418aef35f2c2bf6b81f8805a85767b4f05b47e38c690d51dc083c8",
    "nums_offset": "aca8947cbb30d4b92df6a86f244ddea16c2164302c68904fab20764d8d84158c"
  },
  {
    "counter": 2,
    "secret_key": "56e69c6729aeecdcb4f5e581d458c8d2c9bf9a89c243d744c97f6514b79c31cf",
    "secret": "02ae4c28dd5ed133cee120287ac109d7ee208174aed027a152fcda50b11fd79285",
    "blinding_factor": "bbaae0feabf51c887e13ffbfa0ff2ea93e1b409ee94a799f13f9bafa2e2cab79",
    "nums_offset": "1b24bf9e4da1dd2caa7d0db068c2629bd8dff5f69f19d7838d01c7ff2cfec467"
  },
  {
    "counter": 3,
    "secret_key": "309c694c8a9bc8fae821b38b61359fb3e0f686e4a969555ae6bd25f512c87279",
    "secret": "02eed4cad327a0bf4721c296c808817042a1a1ce50541db9cb934fe40ba6e12e65",
    "blinding_factor": "53bd3a8feb3885b31d72e3557fff891cea38a6d5bfc61261b6040bdac1bc6ce5",
    "nums_offset": "569aa439284b063d76efaa699d854119c2f1089f393425da0d56f0c6e7b60352"
  }
]
```

For counters `0` to `3` both the `0x00` and the `0x01` branch accept at attempt `0`: a digest outside `[1, SECP256K1_N - 1]` is a ~2^-128 event, so no vector reaches a second attempt. An implementation that skips the length framing or reuses the V2 message computes different values and fails these vectors.

Counter `0` also carries `Y = hash_to_curve(secret_bytes)` over the **decoded 33 bytes** of the secret, pinning the binary-secret hashing rule ([NUT-00](../00.md#secret-bytes)).

The **leaf keys** (type `0x03`) at counter `0`, with the index suffix `u32_BE(i)`:

```json
[
  {
    "counter": 0,
    "index": 0,
    "privkey": "bb2994ad0018fe531349a1d30d21011849f400e0ffd880327daf5808c5cbc616",
    "pubkey": "036d121a027877dbc2db721269aa61daade3e47cf4d5575c5b7301bfb236eddf73"
  },
  {
    "counter": 0,
    "index": 1,
    "privkey": "4531a193484a17c7d4bf6ae53e06bf1dd286ef01af78f161bf6e54fc692cae33",
    "pubkey": "03f1bf432127f04265b8d30513d95e1bd95c9d04b556009e4e1e89c57c65d53119"
  },
  {
    "counter": 0,
    "index": 2,
    "privkey": "b0a5c79ab6605d30af21453a1d814391947e6e45186ca1dceeaf8d88a81a13e5",
    "pubkey": "024c9286b83f2d63a83c8378baff17a3239cb9808b0d8cddd6f385a47ead024b94"
  }
]
```

**NOTE**:`i` is not a leaf's position: recover by deriving candidates and matching the tree's keys by value.

The keyset's short ID `02ae658de850edb6` is not a 33-byte scope, so derivation of any type **MUST** be refused for it.

Type `0x04` (quote lock key) frames the mint's [NUT-06](../06.md) identity `pubkey` as `scope_bytes` instead of a keyset id, and has a quote counter of its own. With the same seed and this mint identity:

```json
{
  "mint_pubkey": "0338596797cef0627f653cd6568387361b00314add55d9f1ea9c94f46ae421e3da"
}
```

```json
[
  {
    "counter": 0,
    "privkey": "8140af6b627ddf38f9148c7266dca12d396de9266859648df699727c5b205a99",
    "pubkey": "0292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d209812"
  },
  {
    "counter": 1,
    "privkey": "5980da641d9391abed79f528dbea0b85a61cff419bc93bce744d105779413b7a",
    "pubkey": "02b357c1ec7bdd73e4ede25d68619ee607c632409e89bcc518a82370b3f499615d"
  }
]
```
