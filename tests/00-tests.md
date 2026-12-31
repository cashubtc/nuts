# NUT-00 Test Vectors

Each vector is an independent exchange against fresh mint state.

## BDHKE round-trip

Test vector for `hash_to_curve`, blinding `B_ = Y + r*G`, blind signing `C_ = a*B_` with its DLEQ proof, and unblinding `C = C_ - r*K` (see [BDHKE](../00.md#blind-diffie-hellman-key-exchange-bdhke)).

```shell
secret: 0279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798 # 33 bytes
r: 0000000000000000000000000000000000000000000000000000000000000003 # blinding factor
a: 0000000000000000000000000000000000000000000000000000000000000002 # mint private key
Y: 02d3af1f25e1ac5b66f66a473d9f0287121fbf03dc61888dcccd939184d4686867
K: 02c6047f9441ed7d6d3045406e95c07cd85c778e4b8cef3ca7abac09b95c709ee5
B_: 031edbf8af39aa3d968558b5c8c7ec3858ebeadf278215f5e6f39f4c7aac4e3671
C_: 02350b9e6ad3840d7a96f50338ef2f3a037d68149941a6ff4cb1bdf06477df71e9
e: 97272d461f1f1c2445ba02ed05304838f96e06526cf8c3f6cb60cdea633ec5ad
s: adfd48c29f64d3ab692e8d40d60ff3d24102f1553009d03f1627ec88ed66f414
C: 022b5c16afcc571a7aeeda6e112ae0e0d7bff80c7afab661ecc964c77f63dbe1b6
```

`Y = hash_to_curve(secret)` over the secret's [decoded 33 bytes](../00.md#secret-bytes), `K = a*G`, and `C == a*Y`. `e` and `s` are the [DLEQ proof](../00.md#dleq-proof) under the deterministic nonce (`ctr = 0`). A holder given `r` rebuilds `B_` and `C_` from `C` and verifies the same proof.

## V4 tokens with spend info

One 8-sat proof per token, mint `https://mint.test`, unit `sat`, keyset id `02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871`. Each shape's `C` is its own proof's signature.

Tokens use the short keyset id form. Each shape decodes to the stated `spend_info` fields and re-encodes to the same string.

Bearer (`si.k`, secret is the bare key of `k`):

```json
{
  "secret": "03f4756ca9ec4ec4666358a0b80e2111128404653b821b660129bca3cc84965ea8",
  "C": "020886e2ab87dae4b3019eee365aa81384225e4c2e67ccb90b5e0be9fc7ed395d6",
  "spend_info": {
    "k": "d7a8ee8c26ff0225bbc8812a810cd93b02de778838a052578009f95a32ce7573"
  },
  "token": "cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAKuZY3oUO22YXCBpGFhCGFzeEIwM2Y0NzU2Y2E5ZWM0ZWM0NjY2MzU4YTBiODBlMjExMTEyODQwNDY1M2I4MjFiNjYwMTI5YmNhM2NjODQ5NjVlYThhY1ghAgiG4quH2uSzAZ7uNlqoE4QiXkwuZ8y5C14L6fx-05XWYnNpoWFrWCDXqO6MJv8CJbvIgSqBDNk7At53iDigUleACflaMs51cw"
}
```

Receiver-keyed, no conditions (`si.e` only):

```json
{
  "secret": "03a3e12cc077e5605f36441046f50c114fcc883b079a34028bed66732e3a419e51",
  "C": "022bc68de09ea853865e1dec6af0b16cc1a44e9d3e177ab9940f6bcb71849fd75a",
  "spend_info": {
    "E": "022f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4"
  },
  "token": "cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAKuZY3oUO22YXCBpGFhCGFzeEIwM2EzZTEyY2MwNzdlNTYwNWYzNjQ0MTA0NmY1MGMxMTRmY2M4ODNiMDc5YTM0MDI4YmVkNjY3MzJlM2E0MTllNTFhY1ghAivGjeCeqFOGXh3savCxbMGkTp0-F3q5lA9ry3GEn9daYnNpoWFlWCECL4veTRoHIJNVtKclClxRKOiLhL3cYZq3y6jVabJA7-Q"
}
```

Receiver-keyed with a disclosed tree (`si.e` + `si.t`; the receiver derives `K` from `E`):

```json
{
  "secret": "02d310a4d661e3158e7d360617e739d6bacbf015431b24a43168db0ab99ef8f828",
  "C": "02e6394c738004869dc0b6a1ee48903fa1172ef3538952631efaf3a99d30ee4049",
  "spend_info": {
    "E": "022f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4",
    "tree": [
      "00020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be80"
    ]
  },
  "token": "cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAKuZY3oUO22YXCBpGFhCGFzeEIwMmQzMTBhNGQ2NjFlMzE1OGU3ZDM2MDYxN2U3MzlkNmJhY2JmMDE1NDMxYjI0YTQzMTY4ZGIwYWI5OWVmOGY4MjhhY1ghAuY5THOABIadwLah7kiQP6EXLvNTiVJjHvrzqZ0w7kBJYnNpomFlWCECL4veTRoHIJNVtKclClxRKOiLhL3cYZq3y6jVabJA7-RhdIFYMQACAgABAQQAIQLkk9vxwQ2A81geSQSTCxQEzGwTkA7gdYR0-pSr6MTNEwYABGijvoA"
}
```

A disclosed tree with an explicit internal key (`si.i` + `si.t`; no key handed over, the third-party-signer shape):

```json
{
  "secret": "02d310a4d661e3158e7d360617e739d6bacbf015431b24a43168db0ab99ef8f828",
  "C": "02e6394c738004869dc0b6a1ee48903fa1172ef3538952631efaf3a99d30ee4049",
  "spend_info": {
    "K": "03a3e12cc077e5605f36441046f50c114fcc883b079a34028bed66732e3a419e51",
    "tree": [
      "00020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be80"
    ]
  },
  "token": "cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAKuZY3oUO22YXCBpGFhCGFzeEIwMmQzMTBhNGQ2NjFlMzE1OGU3ZDM2MDYxN2U3MzlkNmJhY2JmMDE1NDMxYjI0YTQzMTY4ZGIwYWI5OWVmOGY4MjhhY1ghAuY5THOABIadwLah7kiQP6EXLvNTiVJjHvrzqZ0w7kBJYnNpomFpWCEDo-EswHflYF82RBBG9QwRT8yIOweaNAKL7WZzLjpBnlFhdIFYMQACAgABAQQAIQLkk9vxwQ2A81geSQSTCxQEzGwTkA7gdYR0-pSr6MTNEwYABGijvoA"
}
```

Script-only (`si.i` + `si.u` + `si.t`). `u` is fixed for a stable vector; a real send uses a fresh one per proof.

```json
{
  "secret": "02fd624911903c21f1d6f7eb109187ef34c0db83490977a990119c75604fcd9186",
  "C": "0349c34ae2fffcefb61064f339a978711057c2c6749259548e37b540f8f2bdac05",
  "spend_info": {
    "K": "038e410e1132178660579000d092bdb20d0dec92dce4acf2dc536dd901355c844e",
    "u": "67fd4bb51a72a479f007b34037ca6f471877c6ff07b9435c9d3d76f78850fe60",
    "tree": [
      "00020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be80"
    ]
  },
  "token": "cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAKuZY3oUO22YXCBpGFhCGFzeEIwMmZkNjI0OTExOTAzYzIxZjFkNmY3ZWIxMDkxODdlZjM0YzBkYjgzNDkwOTc3YTk5MDExOWM3NTYwNGZjZDkxODZhY1ghA0nDSuL__O-2EGTzOal4cRBXwsZ0kllUjje1QPjyvawFYnNpo2FpWCEDjkEOETIXhmBXkADQkr2yDQ3sktzkrPLcU23ZATVchE5hdVggZ_1LtRpypHnwB7NAN8pvRxh3xv8HuUNcnT1294hQ_mBhdIFYMQACAgABAQQAIQLkk9vxwQ2A81geSQSTCxQEzGwTkA7gdYR0-pSr6MTNEwYABGijvoA"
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
      "C": "020886e2ab87dae4b3019eee365aa81384225e4c2e67ccb90b5e0be9fc7ed395d6"
    }
  ],
  "outputs": [
    {
      "amount": 4,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "B_": "026450c8f05b1fb1212011043f6b7307eee22c3b91bc5c8781777b68e3f58713bc"
    },
    {
      "amount": 4,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "B_": "029b2c7d37344930caeaa856b2316337687646c3886b8e0e2b0fba67604eb3f84d"
    }
  ]
}
```

serializes to the following transcript and digest:

```json
{
  "transcript": "1100700100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300210267cfdcab0c4a7e6153f319f845717c8af6505b1d2893857a1cad7c7a7b4a51fe040021020886e2ab87dae4b3019eee365aa81384225e4c2e67ccb90b5e0be9fc7ed395d621004b0100010402002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300207fce85d44238da81b57f42bd920d4499848f4f6575c4fe92dc057ba44eb5669d21004b0100010402002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871030020b34e81ac3980d5062d13cd71ee33955501241252ccadc3d273f7f08e7d6d8ef0",
  "digest": "acbce6dedd0c2cb8aa29b094136d3c004b045688662805beb81ddac22577c7f7",
  "input_id": "b111636fe531a413160310e8eae11bd7c24af5970aa86e5ac27a7079637d31b9",
  "input_digest": "d66a0aa0026af6227a6859b35d8cfb3bc0b8fed69b33036bfad873f846228453"
}
```

and the input's key-path witness over its `input_digest` is:

```json
{
  "signatures": [
    "f3c6a7d6967623a1300844fcefb374dc661e459bd0eabc379641b1a3ee4ab7648c05edb56a8be17fff7cbbddaf7f68c50b6187175795201967cfa8e011fcdd0f"
  ]
}
```

The same witness with a member the verifier does not recognize, or with a `null` member, **MUST** be rejected:

```json
{
  "unknown_member": "{\"signatures\":[\"f3c6a7d6967623a1300844fcefb374dc661e459bd0eabc379641b1a3ee4ab7648c05edb56a8be17fff7cbbddaf7f68c50b6187175795201967cfa8e011fcdd0f\"],\"memo\":\"x\"}",
  "null_member": "{\"signatures\":[\"f3c6a7d6967623a1300844fcefb374dc661e459bd0eabc379641b1a3ee4ab7648c05edb56a8be17fff7cbbddaf7f68c50b6187175795201967cfa8e011fcdd0f\"],\"leaf\":null}"
}
```

**Multiple proof inputs.** The swap above plus a second proof (the [NUT-13 V3](13-tests.md) counter `1` secret), with outputs of `8` and `4`:

```json
{
  "amount": 4,
  "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
  "secret": "039a30b03fb6b43a511aa718c71aae285ba0ae280567f9e124d1f2fb887bbba64a",
  "C": "0336330bf457bc502852b26fa2ba2a7eca90789166280ea956b99ea55cd7837674"
}
```

The transaction and per-input digests, with each proof's key-path signature:

```json
{
  "digest": "754481884221aa23cb9d4f99d31b3f004de29b9602a6bea11ad973387c1973a4",
  "inputs": [
    {
      "input_id": "b111636fe531a413160310e8eae11bd7c24af5970aa86e5ac27a7079637d31b9",
      "input_digest": "37c109fa6f3532ff3817f256b22666b73ace2a94d7c428e59227c2dba36050d4",
      "signature": "752492d77964f9297ed674fad20a6c76ee3c69f590091f5a5bed098dd24912e6f174b420c51d6ee0d74b8f5aa448af82bf052ff2689b8dd75e10e418d16de4a5"
    },
    {
      "input_id": "df994b1ffab3c31545516955e9c4c0f866215a32435e8e26de8eb8691f6bda59",
      "input_digest": "1b9664b61742c933dcd339c67cb67be8f11e54497962f940c83184775ab09fd2",
      "signature": "d29fcef92ac758be7b12ae0504cd70414c7354b62dba88fc203644d5bda71f3cd905d13164386221093ef2d920888d6f0a33ed4ae7d136e5de90cbcb375d10ba"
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
      "C": "020886e2ab87dae4b3019eee365aa81384225e4c2e67ccb90b5e0be9fc7ed395d6"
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
      "B_": "026450c8f05b1fb1212011043f6b7307eee22c3b91bc5c8781777b68e3f58713bc"
    },
    {
      "amount": 2,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "B_": "029b2c7d37344930caeaa856b2316337687646c3886b8e0e2b0fba67604eb3f84d"
    }
  ]
}
```

Each input's `Y` and container record, then the transcript and digests. Only the v3 input signs an input digest; the pre-v3 input's `input_id` is listed only to check the container bytes:

```json
{
  "inputs": [
    {
      "Y": "0267cfdcab0c4a7e6153f319f845717c8af6505b1d2893857a1cad7c7a7b4a51fe",
      "container": "1100700100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300210267cfdcab0c4a7e6153f319f845717c8af6505b1d2893857a1cad7c7a7b4a51fe040021020886e2ab87dae4b3019eee365aa81384225e4c2e67ccb90b5e0be9fc7ed395d6",
      "input_id": "b111636fe531a413160310e8eae11bd7c24af5970aa86e5ac27a7079637d31b9",
      "input_digest": "841d1296edca2218fdb8b27dedbb4831831e7148a831a8fea9db0d622deb9801",
      "signature": "d23e71eeb8274bc6ba096c8472691973ccfcd4ee93a16d2fbe5b2f2bbd33f1611e78cf82bed5453154b23240fa416d491ef2c3e48750404c085cfc6da8e76f08"
    },
    {
      "Y": "029ef117210f475254efd911de93a9d22d471e356f5b1e3f00df8c24bbb37bd3ae",
      "container": "1100570100010202000800456a94ab4e1c46030021029ef117210f475254efd911de93a9d22d471e356f5b1e3f00df8c24bbb37bd3ae04002102a9acc1e48c25eeeb9289b5031cc57da9fe72f3fe2861d264bdc074209b107ba2",
      "input_id": "efbdd5d14874cb021fc962d93a9848553ca65ae101e9b57f6678aa37ffe1ebd9"
    }
  ],
  "transcript": "1100700100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300210267cfdcab0c4a7e6153f319f845717c8af6505b1d2893857a1cad7c7a7b4a51fe040021020886e2ab87dae4b3019eee365aa81384225e4c2e67ccb90b5e0be9fc7ed395d61100570100010202000800456a94ab4e1c46030021029ef117210f475254efd911de93a9d22d471e356f5b1e3f00df8c24bbb37bd3ae04002102a9acc1e48c25eeeb9289b5031cc57da9fe72f3fe2861d264bdc074209b107ba221004b0100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300207fce85d44238da81b57f42bd920d4499848f4f6575c4fe92dc057ba44eb5669d21004b0100010202002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871030020b34e81ac3980d5062d13cd71ee33955501241252ccadc3d273f7f08e7d6d8ef0",
  "digest": "eacf4a7e548eef6faa6b8b9b31291d928c133a18dc45f2f9d992ea7b26f0867d"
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
      "B_": "026450c8f05b1fb1212011043f6b7307eee22c3b91bc5c8781777b68e3f58713bc"
    }
  ]
}
```

```json
{
  "transcript": "12003d0100010802000f71756f74652d6d696e742d303030310300210292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d20981204000021004b0100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300207fce85d44238da81b57f42bd920d4499848f4f6575c4fe92dc057ba44eb5669d",
  "digest": "59c53ba9b740c56714a99328cf55174b3be5d48126e39076661efc016573b1b8",
  "input_id": "d294012dd54976b05eb3e36eb218b9a6d66b19d79ec122944a35b99b8ddd8839",
  "input_digest": "4d1807b09496a8e62bbe4a37e087ca66b7cb6a62b9d380208b046bca7f46c22b"
}
```

**Partial mint.** Issuing 4 against 8-sat mint quote `quote-mint-0004` with 3 already issued, with one 4-sat output:

```
12 003e | 01 0001 04 | 02 000f 71756f...303034 | 03 0021 029290...209812 | 04 0001 03
```

```json
{
  "transcript": "12003e0100010402000f71756f74652d6d696e742d303030340300210292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d2098120400010321004b0100010402002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300207fce85d44238da81b57f42bd920d4499848f4f6575c4fe92dc057ba44eb5669d",
  "digest": "4350aaf5f290ffc1e9e37d2578adee39ebc4bc4639859dfb0e223905b3faa697",
  "lock_pubkey": "0292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d209812",
  "input_id": "c2e4168d079d7ccc6c9fc80c480e75a255282ec41e660afad42cf743c95f14e3",
  "input_digest": "357578d83b8267dfbbef84af5aa09837be70b478e8a71883bb79d849fd06e57c",
  "signature": "f852116873c5d3475861ae026b1eb5d381017330ef7dd4278294b90a29ad2ce0c513432ea1a53770666959272499e7b1d36a262480250baeb092070bad89c9a7"
}
```

The signature **MUST NOT** verify over a transcript that commits amount `8` or `issued` `0`. The mint's blind signature on the output:

```json
{
  "signatures": [
    {
      "amount": 4,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "C_": "0267719367d8bdc33241d7d375e90acfffae6a32c3b46b028f662f42a93392db56",
      "dleq": {
        "e": "681da7b263e2b1154b046dc075b3c3548757290bab54c558be04f1982e03a1a9",
        "s": "03f774fe5536d8d285759ea7e0e3c6558079e530991e75d2c070d18efb6b2b8d"
      }
    }
  ]
}
```

**Serialized quote witnesses.** A mint request's `signature` also accepts a serialized [witness](../00.md#witnesses). The partial mint's signature as a key-path witness:

```json
{
  "signature": "{\"signatures\":[\"f852116873c5d3475861ae026b1eb5d381017330ef7dd4278294b90a29ad2ce0c513432ea1a53770666959272499e7b1d36a262480250baeb092070bad89c9a7\"]}"
}
```

The mint vector with its quote locked to a script-only key, spent by a script-path witness over its [script digest](../10.md#script-path):

```json
{
  "lock_pubkey": "034b15129a9c665f37fbe9f6c80a7fe6ec0c809f34edde98d298aff94a1e8af276",
  "transcript": "12003d0100010802000f71756f74652d6d696e742d30303031030021034b15129a9c665f37fbe9f6c80a7fe6ec0c809f34edde98d298aff94a1e8af27604000021004b0100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300207fce85d44238da81b57f42bd920d4499848f4f6575c4fe92dc057ba44eb5669d",
  "digest": "ae278459fa9712eeebbc1e2ad4edd1a8ad128d52309762292c58e3b014d02328",
  "input_id": "a639745001afaad8964370e8ddc1406bbf14d478c6d56819f188c9b10392fe45",
  "input_digest": "55a7abbd0ffc861f64bff6cf84b44913fe340cda848f8673d0a72632534edd2a",
  "script_digest": "cfde887e5bc2056de21cc4dfbf961a703ecc1293f5c4620d75aad17b2c119595",
  "signature": "{\"leaf\":\"00010200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9\",\"control\":{\"K\":\"028edfebd6fdea3e1d89359af20868a2e76315b36cdb1a79de497a1757ca7bd407\",\"path\":[]},\"signatures\":[\"f4ac6719b7bd42631bed03024910898cd3acf2bfbf7733058b9c4f52acd769cdd7c73ec59e382275381dffe7098b7be472ed287ac00a780f61bd8f94b9092d8b\"]}"
}
```

The same key's signature over `input_digest` instead of `script_digest` **MUST NOT** verify on the script path:

```json
{
  "signature": "{\"leaf\":\"00010200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9\",\"control\":{\"K\":\"028edfebd6fdea3e1d89359af20868a2e76315b36cdb1a79de497a1757ca7bd407\",\"path\":[]},\"signatures\":[\"4a3d1ee72847076fb1f6142bfa3e0a17e7300a4b6ae2be854cdfe6f6be6435a5394e8646b834f928c011c2547bc2af45dabead6a5fbac4611867ce880866d98d\"]}"
}
```

**Batched mint.** A [NUT-29](../29.md) batch of `quote-mint-0002` and `quote-mint-0003` with `quote_amounts` of `[5, 3]` and the mint vector's 8-sat output:

```
12 003d | 01 0001 05 | 02 000f 71756f...303032 | 03 0021 029290...209812 | 04 0000
12 003d | 01 0001 03 | 02 000f 71756f...303033 | 03 0021 02b357...99615d | 04 0000
```

```json
{
  "transcript": "12003d0100010502000f71756f74652d6d696e742d303030320300210292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d20981204000012003d0100010302000f71756f74652d6d696e742d3030303303002102b357c1ec7bdd73e4ede25d68619ee607c632409e89bcc518a82370b3f499615d04000021004b0100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300207fce85d44238da81b57f42bd920d4499848f4f6575c4fe92dc057ba44eb5669d",
  "digest": "08f8a21ffc6ba2fb240e4167e4ef22feb8214f15a8c860a88f2f050fe43c76bf",
  "inputs": [
    {
      "quote_id": "quote-mint-0002",
      "lock_pubkey": "0292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d209812",
      "input_id": "8c7f916779dfba1b7ea2e0d3e69d1ee7eed1895af2891406fe8bdb7fbe0f39aa",
      "input_digest": "1bf2ac5e7177891d0f580bcdb474c725e6dd65d38129a15f407e83270171f735",
      "signature": "06b6823d5f5fadb9c456c89e69738e813cabbd55b0a1595575446bf1b9b2ebbbfae5e65ddefe1181f44c8b667aade015ac861d5cd95978ef579a22154926df46"
    },
    {
      "quote_id": "quote-mint-0003",
      "lock_pubkey": "02b357c1ec7bdd73e4ede25d68619ee607c632409e89bcc518a82370b3f499615d",
      "input_id": "f7a60306c44e910fd5dea355541c4a4bb251220690688279bf08e7d19b3e9e45",
      "input_digest": "163fe0ebc0babcf9b69b8b96cd33fee3f82ffe8fdb18042d2cda68c981a01133",
      "signature": "ed330c56a98694acccdb2b73e65d4d3cb5a3d45eeb7b41b203c37ff01d921d35c6e15106fe8a4dc75232233d40ff4482ef8a89988cdcac713e720b9c3f300fad"
    }
  ]
}
```

**Melt.** Paying melt quote `quote-melt-0001` (amount 8, fee reserve 0, no change outputs) with the swap's 8-sat proof:

```json
{
  "transcript": "1100700100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300210267cfdcab0c4a7e6153f319f845717c8af6505b1d2893857a1cad7c7a7b4a51fe040021020886e2ab87dae4b3019eee365aa81384225e4c2e67ccb90b5e0be9fc7ed395d62200160100010802000f71756f74652d6d656c742d30303031",
  "digest": "e110773b4dcc7a08feb201682cda5eb7d78a0b60c4b4aaa46eb29e83666db4e5",
  "input_id": "b111636fe531a413160310e8eae11bd7c24af5970aa86e5ac27a7079637d31b9",
  "input_digest": "3404ba0a6c1e8faa6b58b73aa46332ca45a947bb7aeb1ef55c8b3b0c2ffc2e86"
}
```

The melt shares the swap's `input_id` but not its `input_digest`, so neither witness verifies in the other transaction.

**Melt with change.** Paying melt quote `quote-melt-0002` (amount 5, fee reserve 3) with the swap's 8-sat proof and two [NUT-08](../08.md) blank outputs (amount 0) carrying the swap's two `B_`. The melt quote output commits `8`, the amount plus the fee reserve. The blank outputs precede the melt quote in the transcript, and each zero amount encodes as `010000`:

```json
{
  "transcript": "1100700100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300210267cfdcab0c4a7e6153f319f845717c8af6505b1d2893857a1cad7c7a7b4a51fe040021020886e2ab87dae4b3019eee365aa81384225e4c2e67ccb90b5e0be9fc7ed395d621004a01000002002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300207fce85d44238da81b57f42bd920d4499848f4f6575c4fe92dc057ba44eb5669d21004a01000002002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871030020b34e81ac3980d5062d13cd71ee33955501241252ccadc3d273f7f08e7d6d8ef02200160100010802000f71756f74652d6d656c742d30303032",
  "digest": "5191d6e0bab62ab4d813a466d4cf801dec3feabb62e264b105ca352c49fa80a4",
  "input_id": "b111636fe531a413160310e8eae11bd7c24af5970aa86e5ac27a7079637d31b9",
  "input_digest": "36d68c5ff599b69364f989b7d03f2b32ee9cb7d52aefab1e4ee29d14603b98dd"
}
```

and the input's key-path witness over its `input_digest` is:

```json
{
  "signatures": [
    "656984bcc10b6d0c8c8adf833ea250816fd672ed76f4a5b92039171041c4011dd277f9e17c39a5a0f37aa192d37119282aacf2c9253fe636a863fcebc077928b"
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
      "C_": "02bee59d936572793518ca5a4c088c317e543aeebacb44565baad3d54371bb03fe",
      "dleq": {
        "e": "230f20e3afeb73b5056bbcc1e8943dc23aa2c854f6eab502b9c71a4686a6c9a0",
        "s": "ea54add36a9708fb92ae898b5c7f4228ca3798655b88512c96921511de296ebb"
      }
    },
    {
      "amount": 2,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "C_": "023a00c103a9dd00b11214e02ecca81c471d9c4af9f9ae7e9bd3e6916e916802e8",
      "dleq": {
        "e": "b225a67828805239c302574fe609ee3b10d76815a7e766efa85c3e4cd153696d",
        "s": "3c3506475ada9251491d605b0979137557b1d329e3e3a8a24d7a690104ce6ab0"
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
  "transcript": "1100700100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300210267cfdcab0c4a7e6153f319f845717c8af6505b1d2893857a1cad7c7a7b4a51fe040021020886e2ab87dae4b3019eee365aa81384225e4c2e67ccb90b5e0be9fc7ed395d62200190100010802000f71756f74652d6d656c742d30303033030000",
  "digest": "98cf1bf959777e5ed450bcffcfc29358dc5ac78344ece3624e6b0c298bdf2c3a",
  "input_id": "b111636fe531a413160310e8eae11bd7c24af5970aa86e5ac27a7079637d31b9",
  "input_digest": "7f65023243eee5d1038c71a8a9cc70df91224f8580ae2cc425dd74e85b78aa03"
}
```

Selecting `fee_index` `1`:

```
22 001a | 01 0001 08 | 02 000f 71756f...303033 | 03 0001 01
```

```json
{
  "transcript": "1100700100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300210267cfdcab0c4a7e6153f319f845717c8af6505b1d2893857a1cad7c7a7b4a51fe040021020886e2ab87dae4b3019eee365aa81384225e4c2e67ccb90b5e0be9fc7ed395d622001a0100010802000f71756f74652d6d656c742d3030303303000101",
  "digest": "cc5d81d67e82d9502925fcbc495a3e3fbfc33ca6e2dd2ffe7d56c8d164a3d149",
  "input_id": "b111636fe531a413160310e8eae11bd7c24af5970aa86e5ac27a7079637d31b9",
  "input_digest": "3ee1cc8fd351bab4115a7a1cfdb22e1fbea49557442730d6becdbe6b2561a2cb"
}
```
