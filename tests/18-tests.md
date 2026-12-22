# NUT-18 Test Vectors

## Version C

These vectors use the [version C encoding](../18.md#version-c-encoding). Each TLV value is the full request before Bech32m encoding. Acceptance below refers to decoding, before choosing a payment method.

### HTTP POST

```json
{
  "i": "a1b2c3d4",
  "a": 8,
  "u": "sat",
  "m": ["https://mint.test"],
  "t": [
    {
      "t": "post",
      "a": "https://shop.test/pay"
    }
  ]
}
```

```shell
tlv=02086131623263336434040800000000000000080601000a121168747470733a2f2f6d696e742e74657374101b1a020101041568747470733a2f2f73686f702e746573742f706179
request=CREQC1QGYXZVTZXF3NXEP5QSYQQQQQQQQQQQQGQCQSQZSJZ958GARSWVAZ7TMDD9H8GTN5V4EHGYQMRGPQZQGYZ458GARSWVAZ7TMNDPHHQTN5V4EHGTMSV9US2Q9CXD
```

The POST body is the [example payload](../18.md#payment-payload). Assume zero input fees. The payer MUST use the same envelope for pre-v3 proofs. The receiver MUST reject a missing token, a mismatched payment identifier or a body containing both `token` and `proofs`.

### Custom transport with HTTP fallback

This request adds a custom transport to the HTTP POST example. For this test only, kind 42 takes a two-byte target shown in hex. The example does not reserve a kind number.

```json
{
  "i": "a1b2c3d4",
  "a": 8,
  "u": "sat",
  "m": ["https://mint.test"],
  "t": [
    {
      "t": 42,
      "a": "ff01"
    },
    {
      "t": "post",
      "a": "https://shop.test/pay"
    }
  ]
}
```

```shell
tlv=02086131623263336434040800000000000000080601000a121168747470733a2f2f6d696e742e7465737410230702012a0402ff011a020101041568747470733a2f2f73686f702e746573742f706179
request=CREQC1QGYXZVTZXF3NXEP5QSYQQQQQQQQQQQQGQCQSQZSJZ958GARSWVAZ7TMDD9H8GTN5V4EHGYPRQUPQZ2SYQTLSZXSZQYQSG9TGW368QUE69UHHX6R0WQH8GETNWSHHQCTEX945JA
```

A payer supporting kind 42 should deliver the [same JSON payload](../18.md#payment-payload) to target `ff01`. A payer supporting only POST skips the opaque target and sends that payload to `https://shop.test/pay`. Both paths preserve `id` = `a1b2c3d4`. A bare token fails validation on either path. A payer supporting neither transport MUST stop before sending payment.

### Ordered alternatives

```json
{
  "d": "Coffee",
  "a": 100,
  "u": "sat",
  "s": true,
  "m": ["https://one.test", "https://two.test"],
  "mp": true,
  "sm": [
    {
      "mn": "bolt11"
    },
    {
      "mn": "onchain",
      "mf": 50
    }
  ],
  "t": [
    {
      "t": "nostr",
      "a": "npub1lycg5qvjtrp3qjf5f7zl382j9x6nrjz9sdhenvyxq8c3808qxmus6gq266",
      "g": [["n", "17"]]
    },
    {
      "t": "post",
      "a": "https://shop.test/pay"
    }
  ]
}
```

```shell
tlv=0106436f666665650408000000000000006406010008000a221068747470733a2f2f6f6e652e746573741068747470733a2f2f74776f2e746573740c000e1d080206626f6c7431311302076f6e636861696e0408000000000000003210492d0201000420f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9060605016e0231371a020101041568747470733a2f2f73686f702e746573742f706179
request=CREQC1QYRYXMMXVEJK2PQGQQQQQQQQQQQXGPSPQQYQQZ3ZZP58GARSWVAZ7TM0DEJJUAR9WD6PQ6R5W3C8XW309A68WMEWW3JHXAQVQQ8P6ZQZQE3X7MR5XYC3XQS8DAHXX6RPD9HQGZQQQQQQQQQQQQEPQJFDQGQSQPPQLYCG5QVJTRP3QJF5F7ZL382J9X6NRJZ9SDHENVYXQ8C3808QXMUSVPS9Q9HQYVFHRGPQZQGYZ458GARSWVAZ7TMNDPHHQTN5V4EHGTMSV9USTKT95G
```

When both transports are available, prefer NIP-17. Otherwise POST is available. The NIP-17 message content and the POST body carry the same JSON object. The listed mints carry no method fee. An unlisted mint supporting only `onchain` requires 150 sat net of input fees.

### Nutroot request

```json
{
  "a": 8,
  "u": "sat",
  "nutroot": {
    "k": "02f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
    "l": [
      "00020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be80"
    ],
    "b": ["02e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd13"]
  }
}
```

```shell
tlv=04080000000000000008060100127b022102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f904323100020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be8006222102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd13
request=CREQC1QSYQQQQQQQQQQQQGQCQSQYNMQGSS97FS3GQEYKXRZPYNGNU9LZW4Y2D4X8YYTQM0NXCGVQ03ZW7WQDHEQSERZQQZQGQQZQGYQQSS9EYNM0CUZRVQ7DVPUJGYJV93GPXVDSFEQRHQWKZ8F755405VFNGNQCQQG69RH6QQVG3PQTJF8KL3CYXCPU6CREYSFYCTZSZVCMQNJQ8WQAVYWNAFF2LGCNX3XUM0XX6
```

The [locking checks](#nutroot-locking) apply. A payer with only pre-v3 proofs MUST refuse this request.

### Extension and framing tests

| TLV hex                          | Result | Reason                                             |
| -------------------------------- | ------ | -------------------------------------------------- |
| `060100`                         | Accept | Unit sat                                           |
| `0601001701ff`                   | Accept | Skip unknown odd type 23                           |
| `0601001801ff`                   | Reject | Unknown even type 24                               |
| `060100fd00fd00`                 | Accept | Skip unknown odd type 253                          |
| `060100fd00fe00`                 | Reject | Unknown even type 254                              |
| `0601000e060502016d0900`         | Accept | Skip odd type 9 inside a method named m            |
| `0601000e060502016d0800`         | Reject | Unknown even type 8 inside a method                |
| `060100060100`                   | Reject | Duplicate unit                                     |
| `06010017001700`                 | Reject | Repeated unknown odd type                          |
| `0800060100`                     | Reject | Decreasing types                                   |
| `fd00060100`                     | Reject | Nonminimal type                                    |
| `06fd000100`                     | Reject | Nonminimal length                                  |
| `0601001702ff`                   | Reject | Truncated unknown odd record                       |
| `0101ff060100`                   | Reject | Invalid UTF-8 in known odd type 1                  |
| `04080000000000000008`           | Reject | Amount without unit                                |
| `0603736174`                     | Reject | Noncanonical sat unit                              |
| `060100080100`                   | Reject | Nonempty flag                                      |
| `060100100a0902012a0402ff010900` | Accept | Unknown odd record inside a custom transport       |
| `060100100a0902012a0402ff010800` | Reject | Unknown even record even if kind 42 is unsupported |
| `0601001000`                     | Reject | Empty transport list                               |
| `06010010020102`                 | Reject | Truncated record inside a transport                |
| `060100100403020101`             | Reject | Missing transport target                           |
| `06010010050402010104`           | Reject | Truncated target length                            |
| `06010010080502010104036162`     | Reject | Target extends past list item boundary             |
| `0601001002ff00`                 | Reject | Truncated BigSize item length                      |

### Bech32m tests

| Request              | Result | Reason                   |
| -------------------- | ------ | ------------------------ |
| `creqc1qcqsqqfldew`  | Accept | Lowercase                |
| `CREQC1QCQSQQFLDEW`  | Accept | Uppercase                |
| `cREQC1QCQSQQFLDEW`  | Reject | Mixed case               |
| `CREQC1QCQSQQFLDEQ`  | Reject | Bad checksum             |
| `creqc1qcqsq440puv`  | Reject | Original Bech32 checksum |
| `creqc1qcqspaltcyu`  | Reject | Nonzero padding          |
| `creqc1qcqsqq8w0m0c` | Reject | Excess padding           |

## Version A

The following are JSON-formatted payment requests and their encoded counterparts.

### Basic Payment Request

A basic payment request with required fields.

```json
{
  "i": "b7a90176",
  "a": 10,
  "u": "sat",
  "m": ["https://8333.space:3338"],
  "t": [
    {
      "t": "nostr",
      "a": "nprofile1qqsgm6qfa3c8dtz2fvzhvfqeacmwm0e50pe3k5tfmvpjjmn0vj7m2tgpz3mhxue69uhhyetvv9ujuerpd46hxtnfduq3wamnwvaz7tmjv4kxz7fw8qenxvewwdcxzcm99uqs6amnwvaz7tmwdaejumr0ds4ljh7n",
      "g": [["n", "17"]]
    }
  ]
}
```

Encoded (CBOR serialized to base64url):

```
creqApWF0gaNhdGVub3N0cmFheKlucHJvZmlsZTFxcXNnbTZxZmEzYzhkdHoyZnZ6aHZmcWVhY213bTBlNTBwZTNrNXRmbXZwamptbjB2ajdtMnRncHozbWh4dWU2OXVoaHlldHZ2OXVqdWVycGQ0Nmh4dG5mZHVxM3dhbW53dmF6N3RtanY0a3h6N2Z3OHFlbnh2ZXd3ZGN4emNtOTl1cXM2YW1ud3Zhejd0bXdkYWVqdW1yMGRzNGxqaDduYWeBgmFuYjE3YWloYjdhOTAxNzZhYQphdWNzYXRhbYF3aHR0cHM6Ly84MzMzLnNwYWNlOjMzMzg
```

### HTTP Transport Payment Request

A payment request using HTTP POST transport.

```json
{
  "i": "a2c12f45",
  "a": 50,
  "u": "sat",
  "m": ["https://cashu.example.com"],
  "t": [
    {
      "t": "post",
      "a": "https://api.example.com/receive"
    }
  ]
}
```

Encoded:

```
creqApWF0gaJhdGRwb3N0YWF4H2h0dHBzOi8vYXBpLmV4YW1wbGUuY29tL3JlY2VpdmVhaWhhMmMxMmY0NWFhGDJhdWNzYXRhbYF4GWh0dHBzOi8vY2FzaHUuZXhhbXBsZS5jb20=
```

### Nostr Transport Payment Request

A payment request using Nostr transport with NIP-17 support.

```json
{
  "i": "f92a51b8",
  "a": 100,
  "u": "sat",
  "m": ["https://mint1.example.com", "https://mint2.example.com"],
  "t": [
    {
      "t": "nostr",
      "a": "npub1qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq28spj3",
      "g": [
        ["n", "17"],
        ["n", "9735"]
      ]
    }
  ]
}
```

Encoded:

```
creqApWF0gaNhdGVub3N0cmFheD9ucHViMXFxcXFxcXFxcXFxcXFxcXFxcXFxcXFxcXFxcXFxcXFxcXFxcXFxcXFxcXFxcXFxcXFxcXEyOHNwajNhZ4KCYW5iMTeCYW5kOTczNWFpaGY5MmE1MWI4YWEYZGF1Y3NhdGFtgngZaHR0cHM6Ly9taW50MS5leGFtcGxlLmNvbXgZaHR0cHM6Ly9taW50Mi5leGFtcGxlLmNvbQ==
```

### Minimal Payment Request

A payment request with only required fields and no transport specified (implying in-band transport).

```json
{
  "i": "7f4a2b39",
  "u": "sat",
  "m": ["https://mint.example.com"]
}
```

Encoded:

```
creqAo2FpaDdmNGEyYjM5YXVjc2F0YW2BeBhodHRwczovL21pbnQuZXhhbXBsZS5jb20=
```

### Preferred Mint List with Supported Methods

A payment request specifying a preferred mint list with `mp` set to `true` and the supported payment methods (`sm`). `bolt12` carries a per-method fee (`mf`) that applies to payments from non-preferred mints.

```json
{
  "i": "preferred_fee_methods",
  "a": 100,
  "u": "sat",
  "m": ["https://mint.example.com"],
  "mp": true,
  "sm": [{ "mn": "bolt11" }, { "mn": "bolt12", "mf": 5 }]
}
```

Encoded:

```
creqApmFpdXByZWZlcnJlZF9mZWVfbWV0aG9kc2FhGGRhdWNzYXRhbYF4GGh0dHBzOi8vbWludC5leGFtcGxlLmNvbWJtcPVic22CoWJtbmZib2x0MTGiYm1uZmJvbHQxMmJtZgU=
```

### Nutroot Locking

A request for 8 sat to the payee's static key (well-known test key `3`), under a requested `after` leaf naming a co-signer key (test key `4`) that its owner tags blind-me; the payee relays the tag in `b`. The payer must reproduce the leaf bytes except for the designated key substitution ([NUT-10](../10.md#specified-spending-conditions)). Paid with ephemeral key `5`, the resulting proof's internal key and blinded leaf are the [NUT-28 slot-map vectors](28-tests.md#nutroot-secrets-v3-the-slot-map)' `slot0_blinded` and `leaf_with_blinded_slot1`.

```json
{
  "a": 8,
  "u": "sat",
  "nutroot": {
    "k": "02f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
    "l": [
      "00020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be80"
    ],
    "b": ["02e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd13"]
  }
}
```

#### NUMS (leaves-only) request

A request locking payments to their leaves only: `k` is the [NUMS point](../10.md#the-internal-key), and the leaf's key (test key `4`) is tagged blind-me, so the payment's ephemeral travels. The payer derives `K = H + u*G` with a fresh `u` per output; `u` is fixed to the scalar of a small test key here for a stable vector.

```json
{
  "a": 8,
  "u": "sat",
  "nutroot": {
    "k": "0250929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0",
    "l": [
      "00020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be80"
    ],
    "b": ["02e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd13"]
  }
}
```

Encoded:

```
creqAo2FhCGF1Y3NhdGdudXRyb290o2FreEIwMjUwOTI5Yjc0YzFhMDQ5NTRiNzhiNGI2MDM1ZTk3YTVlMDc4YTVhMGYyOGVjOTZkNTQ3YmZlZTlhY2U4MDNhYzBhbIF4YjAwMDIwMjAwMDEwMTA0MDAyMTAyZTQ5M2RiZjFjMTBkODBmMzU4MWU0OTA0OTMwYjE0MDRjYzZjMTM5MDBlZTA3NTg0NzRmYTk0YWJlOGM0Y2QxMzA2MDAwNDY4YTNiZTgwYWKBeEIwMmU0OTNkYmYxYzEwZDgwZjM1ODFlNDkwNDkzMGIxNDA0Y2M2YzEzOTAwZWUwNzU4NDc0ZmE5NGFiZThjNGNkMTM=
```

Paying it with ephemeral key `5` and `u` = scalar `7` blinds the leaf key at slot 1 (the [NUT-28 vectors](28-tests.md)' blinded leaf, byte for byte); the resulting proof carries:

```json
{
  "secret": "02fb23814e330739413a6e3982a21916002962002bc101ac105a28e0cf3bcb46d1",
  "spend_info": {
    "E": "022f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4",
    "K": "028edfebd6fdea3e1d89359af20868a2e76315b36cdb1a79de497a1757ca7bd407",
    "u": "0000000000000000000000000000000000000000000000000000000000000007",
    "tree": [
      "000202000101040021039ca57991c48db95252bff61e02c31cf9b1e9ec2ef27d9dee33db6f0324e6ca8106000468a3be80"
    ]
  }
}
```

Paid instead with the payer's own key (test key `6`) in the blind-me slot, the proof still reconstructs and its tree matches the request one-to-one. The owner of key `4` **MUST** reject it, since none of its slot keys reproduces the substituted key:

```json
{
  "secret": "02d8c1a2b8dfb450e12c7bbabf07b26b14c06d8bf695a2fa36a813b6eac64be6e7",
  "spend_info": {
    "E": "022f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4",
    "K": "028edfebd6fdea3e1d89359af20868a2e76315b36cdb1a79de497a1757ca7bd407",
    "u": "0000000000000000000000000000000000000000000000000000000000000007",
    "tree": [
      "00020200010104002103fff97bd5755eeea420453a14355235d382f6472f8568a18b2f057a146029755606000468a3be80"
    ]
  }
}
```

The same request without its `b` entry blinds nothing, so no ephemeral is picked and none travels: spend info **MUST** omit `E`. Paid with `u` = scalar `9`, the requested leaf comes back verbatim:

```json
{
  "secret": "030b5dc180dd2ef76be0f0319fc5c254511fede8c8563a823d3b0fcd6f9012a0b2",
  "spend_info": {
    "K": "03b948fab26606a34380c4515ece4c27d25fcf53eb95d1041630ab44f2be4f7331",
    "u": "0000000000000000000000000000000000000000000000000000000000000009",
    "tree": [
      "00020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be80"
    ]
  }
}
```

A second payment picks a fresh `u` (and, where the request blinds, a fresh ephemeral) and lands on a different secret.

A NUMS request whose leaves are all `commit` (here the [NUT-10 commit leaf](10-tests.md#worked-example-a-commit-leaf)) has no spend path, and a payer **MUST** refuse it:

```json
{
  "a": 8,
  "u": "sat",
  "nutroot": {
    "k": "0250929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0",
    "l": [
      "000408002064451ff981aa92887b070762e97302df00a0ab97a853c323394b0a9cfaf46fae"
    ]
  }
}
```
