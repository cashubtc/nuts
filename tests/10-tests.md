# NUT-10 Test Vectors

These vectors cover [nutroot secrets](../10.md#nutroot-secrets-v3-keysets). All signatures are BIP-340 with the auxiliary randomness fixed to 32 zero bytes, which makes them reproducible; verifiers **MUST** accept any valid signature.

## Conventions

Tag hashes ([NUT-10](../10.md)); the NUMS point is `0250929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0`:

| Tag                   | `SHA256(tag)`                                                      |
| --------------------- | ------------------------------------------------------------------ |
| `Cashu_NutrootLeaf`   | `e19ba80c5d6798399efd68b1d3b0e7ad57e79a2777310a9e6334934ee7a0b52b` |
| `Cashu_NutrootBranch` | `f54194fd19dabbcca1474f329fe5ec065fc54d94063d14ae820788ba5bd8e55e` |
| `Cashu_NutrootTweak`  | `cc14d6872e6d0bc79a3dadb4c43f9362916bb6df512126dda139e65b812facd1` |

The keys throughout are the well-known small test keys, written `key N` for the private scalar `N`:

| Key | Compressed public key                                                |
| --- | -------------------------------------------------------------------- |
| `3` | `02f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9` |
| `4` | `02e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd13` |
| `5` | `022f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4` |
| `6` | `03fff97bd5755eeea420453a14355235d382f6472f8568a18b2f057a1460297556` |
| `7` | `025cbdf0646e5db4eaa398f365f2ea7a0e3d419b7e0330e39ce92bddedcac4f9bc` |
| `9` | `03acd484e2f0c7f65309ad178a9f559abde09796974c57e714c35f110dfc27ccbe` |

## Serialized leaves

The `after` leaf used throughout, spelled out (`n = 1`, `keys = [key 4]`, `time = 1755561600`):

```
00 02 | 02 0001 01 | 04 0021 02e493...c4cd13 | 06 0004 68a3be80
```

```json
{
  "threshold_1of1_key3": "00010200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
  "threshold_2of2_keys3_4": "00010200010204004202f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f902e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd13",
  "hashlock_hash": "a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1",
  "hashlock_1of1_key3": "00030200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9080020a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1",
  "after_1of1_key4": "00020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be80"
}
```

## The tree fold

A three-leaf tree (`threshold_1of1_key3`, `after_1of1_key4`, `hashlock_1of1_key3`, in transmitted order). Sorted by leaf hash the order is `h0, h2, h1`: `h0` and `h2` pair and `h1` is promoted, so the path for leaf 2 is `[h0, h1]`.

```json
{
  "three_leaf_tree": [
    "00010200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
    "00020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be80",
    "00030200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9080020a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1"
  ],
  "root": "3d4fbecf46f5c716d7cebd48863f3c4ab89e675e3beb4b3a28f3bd13b49d43ad",
  "path_for_index_2": [
    "23e8ff1693496ecad495b7ed3cdd7f8595c52a3adc0b92475835b0fb839116cb",
    "9ed9c0b8907f7af4fce51cbeac218907bbf80ba40f3342df2406bce30616589a"
  ],
  "internal_key": "03a3e12cc077e5605f36441046f50c114fcc883b079a34028bed66732e3a419e51",
  "secret": "022d17fddb224e53e12b40c58ab3e8828d08931640105c52fc4eaf765ed51b9999"
}
```

The commitment also verifies through `path_for_index_2` from leaf 2 alone.

Two copies of `threshold_1of1_key3` under internal key `6`: the root is `tagged_hash("Cashu_NutrootBranch", h || h)`, not the single-leaf `h`, and either copy spends with `path = [h]`:

```json
{
  "leaves": [
    "00010200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
    "00010200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9"
  ],
  "leaf_hash": "23e8ff1693496ecad495b7ed3cdd7f8595c52a3adc0b92475835b0fb839116cb",
  "merkle_root": "1eaf291448e2f3c3a4fc00bfd591917bbb807e63af0fb905d054002bddd2cbc6",
  "internal_key": "03fff97bd5755eeea420453a14355235d382f6472f8568a18b2f057a1460297556",
  "secret": "03dd2f11ab23b670222ada50325b5d49cd07e1d7a721d9b52fa2039df1f1b0dbfd"
}
```

Five `commit` leaves whose `hash` is `uint256_be(i)` for `i` in `0..4`. Sorted by leaf hash the order is `h0, h1, h4, h3, h2`; the levels above keep that order, so `h2` is promoted twice and its path is one sibling.

```json
{
  "leaves": [
    "00040800200000000000000000000000000000000000000000000000000000000000000000",
    "00040800200000000000000000000000000000000000000000000000000000000000000001",
    "00040800200000000000000000000000000000000000000000000000000000000000000002",
    "00040800200000000000000000000000000000000000000000000000000000000000000003",
    "00040800200000000000000000000000000000000000000000000000000000000000000004"
  ],
  "leaf_hashes": [
    "05b902a6c6e5377ac3a3b93e3462fce75f814c3e408f89145f3cf322a003eb0f",
    "286e16e868323f95501543ee9aae0da89e34c1dfa167ebcb8e746e9babcaf886",
    "562fc5b49cf68d9f3d8d9d7ddc3e1f52b4df5cae5258def2bdecc1155b01b4b8",
    "4c780cd9c644de1942c0704a1b5cff776243a6f088c6f688511e2d94004e86ce",
    "4a1354e62955e17a4b4bda00ee145acb2088b81f4253acf4d8d274b2282cfa86"
  ],
  "merkle_root": "08ded689dfa100f1ef1ad68c4e5696e99670bb5a7d0225f34f2f85f3053cde53",
  "paths": [
    [
      "286e16e868323f95501543ee9aae0da89e34c1dfa167ebcb8e746e9babcaf886",
      "3b9477ce1bb3e0588966ad6d26ac290bf9838abb32915928f9b1d7317fa7d59a",
      "562fc5b49cf68d9f3d8d9d7ddc3e1f52b4df5cae5258def2bdecc1155b01b4b8"
    ],
    [
      "05b902a6c6e5377ac3a3b93e3462fce75f814c3e408f89145f3cf322a003eb0f",
      "3b9477ce1bb3e0588966ad6d26ac290bf9838abb32915928f9b1d7317fa7d59a",
      "562fc5b49cf68d9f3d8d9d7ddc3e1f52b4df5cae5258def2bdecc1155b01b4b8"
    ],
    ["9226021183059036a870b19486aa04579b406f4eddf11f8ba432cf92b7d13aa8"],
    [
      "4a1354e62955e17a4b4bda00ee145acb2088b81f4253acf4d8d274b2282cfa86",
      "99cac68e791a8c74dcd723f39db7cda19170be30ecfa065d803436c1426349f0",
      "562fc5b49cf68d9f3d8d9d7ddc3e1f52b4df5cae5258def2bdecc1155b01b4b8"
    ],
    [
      "4c780cd9c644de1942c0704a1b5cff776243a6f088c6f688511e2d94004e86ce",
      "99cac68e791a8c74dcd723f39db7cda19170be30ecfa065d803436c1426349f0",
      "562fc5b49cf68d9f3d8d9d7ddc3e1f52b4df5cae5258def2bdecc1155b01b4b8"
    ]
  ]
}
```

## Worked example: receiver-keyed proof with a refund leaf

Alice pays Carol, refundable to Alice after `time`. Carol's static key is key `3`, Alice's refund key is key `4`, Alice's ephemeral is key `5`. The internal key is Carol's static key blinded at slot 0 ([NUT-28](../28.md#nutroot-secrets-v3-keysets)); the tree is the single `after` leaf.

```json
{
  "carol_static": "02f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
  "ephemeral_E": "022f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4",
  "slot0_r": "7dfb649b0edda814f7cf0feb889e5657eb2083a528aa60a3a943fe0cea066181",
  "internal_key": "03a3e12cc077e5605f36441046f50c114fcc883b079a34028bed66732e3a419e51",
  "leaf": "00020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be80",
  "merkle_root": "9ed9c0b8907f7af4fce51cbeac218907bbf80ba40f3342df2406bce30616589a",
  "tweak": "b3b7846b14be0650bb03272d179931221637744d1997df80bf27d2df5effe8a4",
  "secret": "02d310a4d661e3158e7d360617e739d6bacbf015431b24a43168db0ab99ef8f828",
  "keypath_priv": "31b2e906239bae65b2d23718a037877b46a91b0b92f99fe8a899725f78d008e7"
}
```

`keypath_priv` is the key Carol signs with.

The witnesses below sign an **illustrative** input digest, `SHA256("illustrative transaction transcript")` = `e1d7170b89a2b6eedec90453e32b6c320dfadd590e6a6454bddec95a0e3834cd`. Carol's key-path witness:

```json
{
  "signatures": [
    "619e0726595b5adff06cc3e6ea1c409f10f7b064cf8888f0eed0efbac854eabf4632642930bdc7c4d7d983379301a4f263991dbd19d96e5ebcfab9e8583bd510"
  ]
}
```

Alice's script-path witness after the locktime, over the script digest `e3b48916cf9e794ad1242edf3120d354cdd252057e2f685f4afef082fe9b5545`:

```json
{
  "leaf": "00020200010104002102e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd1306000468a3be80",
  "control": {
    "K": "03a3e12cc077e5605f36441046f50c114fcc883b079a34028bed66732e3a419e51",
    "path": []
  },
  "signatures": [
    "8e78d060669184b2aad25d26dc7b332c3c75c4f669d3cfcb39c203e84ebaa8db61e8b28e161b2009b524c3bd8f554aaa498e7bf583b2870948b2c17bbca0dc7e"
  ]
}
```

For contrast, a bearer proof with no conditions: private key `7` travels as spend info `k`, and the secret is its bare public key `025cbdf0646e5db4eaa398f365f2ea7a0e3d419b7e0330e39ce92bddedcac4f9bc`.

## Worked example: a commit leaf

A NUMS offset `u = 7` (the offset of the [NUT-18 vectors](18-tests.md)) over a `threshold` leaf `n = 1` for key `3` and a `commit` leaf whose `hash` is `SHA256("external data")`. Key `3` spends through the `threshold` leaf with `path = [leaf_hash_commit]`; a witness revealing `leaf_commit` **MUST** be rejected.

```json
{
  "K": "028edfebd6fdea3e1d89359af20868a2e76315b36cdb1a79de497a1757ca7bd407",
  "hash": "64451ff981aa92887b070762e97302df00a0ab97a853c323394b0a9cfaf46fae",
  "leaf_threshold": "00010200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
  "leaf_commit": "000408002064451ff981aa92887b070762e97302df00a0ab97a853c323394b0a9cfaf46fae",
  "leaf_hash_threshold": "23e8ff1693496ecad495b7ed3cdd7f8595c52a3adc0b92475835b0fb839116cb",
  "leaf_hash_commit": "20cccc22a45ddfdbec0647032487870dbeadb03471164eb6767b1234f9914f27",
  "merkle_root": "a23cd934664be4637fd2d9a16febca5ed06e7e3d0adef2231eeb7bcacaa156cd",
  "tweak": "26992654d7ef6a6422bc84867ce87e7c641a59dacf86e2b339e434a92af374cf",
  "secret": "028f86ae14b1a813b7093473faf7b1024979dd6da4db0790126daa2922331afce0"
}
```

## Rejection vectors

`threshold_1of1_key3` with a four-byte field `0x09` appended is malformed. The same leaf's bytes under the never-allocated type `0xff` parse to nothing: a tree containing it still commits, but a witness revealing it **MUST** be rejected.

```json
{
  "leaf_unknown_field": "00010200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9090004deadbeef",
  "leaf_unknown_type": "00ff0200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9"
}
```

A `commit` leaf with any other field is malformed, eg with `n = 1`:

```json
{
  "leaf_commit_with_n": "00040200010108002064451ff981aa92887b070762e97302df00a0ab97a853c323394b0a9cfaf46fae"
}
```

A leaf missing a field of its type is malformed: `threshold_1of1_key3` without `n`, and its fields under `after` and `hashlock` without `time` or `hash`. So is `n = 0`, and a 2-of-2 over `02 || x` and `03 || x` of key `3`, where one signature would count for both keys:

```json
{
  "threshold_missing_n": "000104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
  "after_missing_time": "00020200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
  "hashlock_missing_hash": "00030200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
  "threshold_n_zero": "00010200010004002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
  "threshold_same_x_keys": "00010200010204004202f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f903f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9"
}
```

Listing Carol's key-path signature twice, or Alice's script-path signature twice (her leaf lists one key), makes each witness above invalid.

Script-path `signatures` follow the order of the leaf's keys. `threshold_2of2_keys3_4` over the illustrative input digest has the script digest `607bf71498a28e7dcfbb70972288fd91a993a156e854184330dbb9f3df64d5c5`; keys `3` and `4` sign it. `valid_keys3_4` satisfies the leaf. The same two signatures swapped, and key `3`'s signature listed twice, **MUST** each be rejected:

```json
{
  "valid_keys3_4": [
    "828e384961cb05a019d18a9b0512e7ca83aa2c243d42f91ed674073a3712433c6c5a2c2a3618a24f6d819b81ce3a78403a21fd0f0f8664487ef06cf98ef45275",
    "f1c05e1cebb17b327f4905626a2226831346c2e1d18150c6d561e2f11f34112fcc4c880e39c545e36408c60fc0a792d6ff2dacfd7ea52bd14b805e459cb835de"
  ],
  "invalid_out_of_order": [
    "f1c05e1cebb17b327f4905626a2226831346c2e1d18150c6d561e2f11f34112fcc4c880e39c545e36408c60fc0a792d6ff2dacfd7ea52bd14b805e459cb835de",
    "828e384961cb05a019d18a9b0512e7ca83aa2c243d42f91ed674073a3712433c6c5a2c2a3618a24f6d819b81ce3a78403a21fd0f0f8664487ef06cf98ef45275"
  ],
  "invalid_repeated_key": [
    "828e384961cb05a019d18a9b0512e7ca83aa2c243d42f91ed674073a3712433c6c5a2c2a3618a24f6d819b81ce3a78403a21fd0f0f8664487ef06cf98ef45275",
    "828e384961cb05a019d18a9b0512e7ca83aa2c243d42f91ed674073a3712433c6c5a2c2a3618a24f6d819b81ce3a78403a21fd0f0f8664487ef06cf98ef45275"
  ]
}
```

The same leaf with `n = 1` is `00010200010104004202f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f902e493dbf1c10d80f3581e4904930b1404cc6c13900ee0758474fa94abe8c4cd13`, with the script digest `beb3672bc48b171417205e80e9729d961a5a26d32972a4b0f5c4ad82bde6db9c`. Either key's signature alone satisfies it, so `valid_key4` skips the first listed key. Key `3`'s signature followed by an entry that does not verify, here key `4`'s signature from the 2-of-2 above, **MUST** be rejected:

```json
{
  "valid_key3": [
    "5c8e2a2f05a0bb83ac4e5b0e1843c075be39796ef923728905e60616b48905c0364da419e21264de404280cfed6c384988471e31455fa69a81deef7259454708"
  ],
  "valid_key4": [
    "275ccc36ed6153101160d0f6d647020af531268d4911bb46a11b9ee7d45d11f2090840fd206b78476b7f82a757372fef6d4e764cf69b63e261f8c9031e176e4b"
  ],
  "invalid_entry_does_not_verify": [
    "5c8e2a2f05a0bb83ac4e5b0e1843c075be39796ef923728905e60616b48905c0364da419e21264de404280cfed6c384988471e31455fa69a81deef7259454708",
    "f1c05e1cebb17b327f4905626a2226831346c2e1d18150c6d561e2f11f34112fcc4c880e39c545e36408c60fc0a792d6ff2dacfd7ea52bd14b805e459cb835de"
  ]
}
```

Receive-time verification **MUST** reject each of these spend infos. The first three are on the bearer proof of [NUT-13 V3](13-tests.md) counter `0`, the rest on the [commit leaf](#worked-example-a-commit-leaf) proof:

```json
{
  "k_with_E": {
    "secret": "0240c186f3e19f6f8cd00db81c5266d5c74ddca48ff848efd0e3e125b2846f30d9",
    "spend_info": {
      "k": "930c88ad9dc8531c147862d4ef9c0981200ff1f510c0a9e1c024db725a1d56c6",
      "E": "022f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4"
    }
  },
  "k_with_u": {
    "secret": "0240c186f3e19f6f8cd00db81c5266d5c74ddca48ff848efd0e3e125b2846f30d9",
    "spend_info": {
      "k": "930c88ad9dc8531c147862d4ef9c0981200ff1f510c0a9e1c024db725a1d56c6",
      "u": "0000000000000000000000000000000000000000000000000000000000000007"
    }
  },
  "k_with_other_K": {
    "secret": "0240c186f3e19f6f8cd00db81c5266d5c74ddca48ff848efd0e3e125b2846f30d9",
    "spend_info": {
      "k": "930c88ad9dc8531c147862d4ef9c0981200ff1f510c0a9e1c024db725a1d56c6",
      "K": "02f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9"
    }
  },
  "empty_tree": {
    "secret": "028f86ae14b1a813b7093473faf7b1024979dd6da4db0790126daa2922331afce0",
    "spend_info": {
      "K": "028edfebd6fdea3e1d89359af20868a2e76315b36cdb1a79de497a1757ca7bd407",
      "u": "0000000000000000000000000000000000000000000000000000000000000007",
      "tree": []
    }
  },
  "u_without_tree": {
    "secret": "028f86ae14b1a813b7093473faf7b1024979dd6da4db0790126daa2922331afce0",
    "spend_info": {
      "K": "028edfebd6fdea3e1d89359af20868a2e76315b36cdb1a79de497a1757ca7bd407",
      "u": "0000000000000000000000000000000000000000000000000000000000000007"
    }
  },
  "u_without_K": {
    "secret": "028f86ae14b1a813b7093473faf7b1024979dd6da4db0790126daa2922331afce0",
    "spend_info": {
      "u": "0000000000000000000000000000000000000000000000000000000000000007",
      "tree": [
        "00010200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
        "000408002064451ff981aa92887b070762e97302df00a0ab97a853c323394b0a9cfaf46fae"
      ]
    }
  },
  "tree_without_key": {
    "secret": "028f86ae14b1a813b7093473faf7b1024979dd6da4db0790126daa2922331afce0",
    "spend_info": {
      "tree": [
        "00010200010104002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
        "000408002064451ff981aa92887b070762e97302df00a0ab97a853c323394b0a9cfaf46fae"
      ]
    }
  }
}
```

## Empty tweak

The empty tweak, `t = tagged_hash("Cashu_NutrootTweak", K)` with no merkle root, for `K` = public key of `3`:

```json
{
  "internal_key": "02f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
  "tweak": "764c0e0da0d17acb5cc863fbe939211869e04e522c017171a0b71e91d5b69908",
  "secret": "03b2bb251c006ae42d9c19f3157d02b3c347b1fb6512885225a8699a06d9233aee",
  "keypath_priv": "764c0e0da0d17acb5cc863fbe939211869e04e522c017171a0b71e91d5b6990b"
}
```
