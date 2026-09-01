# NUT-XX Test Vectors

These vectors are normative. They cover the construction of an element, the derivation of a position, the layout of a bitmap, the backfill at migration and the message that a mint signs for a segment. The reference script at the end of this file produces every value below. An implementation can therefore generate this document again, and it does not need to trust it.

### Element derivation

An element commits to the kind, the identifier and the new state of an object. A 32-bit big-endian byte count prefixes all three fields. The constant domain separator `Cashu_StateFilter_v1` comes first.

The `Y` values below are the outputs of the hash-to-curve function in [NUT-00]. These vectors therefore chain onto the test vectors of NUT-00.

```shell
# Test 1 (proof_state, Y of hash_to_curve(0x0000...0000))
Y:     024cce997d3b518f739663b757deaec95bcd9473c30a14ac2fd04023a739d1a725
E:     dce02b593be7ddd8abe04bcaf19e35094c67429c21ef5c62ab5550841a603f06 # state SPENT

# Test 2 (proof_state, Y of hash_to_curve(0x0000...0001))
Y:     022e7158e11c9506f1aa4248bf531298daa7febd6194f003edcd9b93ade6253acf
E:     e0393bc41dee7200865edd731ccf50864194606d81780c69c6b063df5810de45 # state SPENT

# Test 3 (proof_state, Y of hash_to_curve(0x0000...0002))
Y:     026cdbe15362df59cd1dd3c9c11de8aedac2106eca69236ecd9fbe117af897be4f
E:     7a66c6493f52021a890e14e9c75d3fdabf6614a56aafdeb794d35a50f948af7e # state SPENT

# Test 4 (proof_state, Y of the NUT-07 example)
Y:     02599b9ea0a1ad4143706c2a5a4a568ce442dd4313e1cf1f7f0b58a317c1a355ee
E:     e813cc139a0a342be273fc1de476e0a2b5bc31fe3f2b465e58d708ef63f23d62 # state SPENT

# Test 5 (proof_state, Y of the NUT-17 example)
Y:     02e208f9a78cd523444aadf854a4e91281d20f67a923d345239c37f14e137c7c3d
E:     01cc40295f336f97a9b46fffeb128d4ec4f70a05b5e89fd5e9179d72767f2c14 # state SPENT
```

### State separation

The same `Y` gives a different element for each state. A wallet computes one candidate for each state that it wants to detect. This section lists `UNSPENT`, because a proof that returns to `UNSPENT` after `PENDING` is an insertion event. The `UNSPENT` state that issuance creates is not an insertion event.

```shell
# All three use Y = 024cce997d3b518f739663b757deaec95bcd9473c30a14ac2fd04023a739d1a725
UNSPENT: 533e37f559ec5fcf8bd7eac154b08d7df4a3970a426380063bdb34edb44b68bb
PENDING: 8baa493d59d4d95de2f2c04cca1eace28bcefbfabc88c1ff4c9f17fe58bf5a7b
SPENT:   dce02b593be7ddd8abe04bcaf19e35094c67429c21ef5c62ab5550841a603f06
```

### Quote elements

All of the vectors below use the quote ID `019e6d5a-2347-7000-8afa-051ae571f334`. The first four share that ID, and they differ only by `kind` and `state`. The length prefixes in the preimage must keep those two fields apart. A kind carries no payment method, so these vectors hold for BOLT11, BOLT12 and onchain.

```shell
# Test 1 (mint quote: state is the empty string)
Kind:  mint_quote
State: ""
E:     35ed99b8bfd3097979009f605da85c27c11819604b21a78bbed8d8b018d932d8

# Test 2 (melt quote states)
Kind:  melt_quote
E:     23271db7462d9fa843ae39d6d41fb5afc26a644b64f29b88b39be92945f55944 # state UNPAID
E:     f3648aff04eb3ef749c1024f4b44cc8c40360210aa3ca60b57924d92bef31d10 # state PENDING
E:     8a5b9cecaaf0ecd6edbb1a5aaffd770e43d180080126538f1489575ad9e09122 # state PAID

# Test 3 (the quote id is hashed verbatim: uppercasing it changes the element,
#         so implementations must not normalize case)
Kind:  mint_quote
Quote: 019E6D5A-2347-7000-8AFA-051AE571F334
E:     50800ed2e2532d29409724cedce3ff6d1a33d6a2d0551ffaa8cbf5a52749fce9
```

The state field of a mint quote is empty. Each change of one quote after its creation therefore inserts the same `E`, and each of those insertions adds one to `count`.

### Blind signature elements

A `blind_signature` element commits to the kind, the blinded message `B_` and an empty state. The `B_` values below are the outputs of the blinding step in [NUT-00], so these vectors chain onto the test vectors of NUT-00. [NUT-13][NUT-13] and [NUT-00][NUT-00] define the derivation from a seed to `B_`, and their own vectors cover it. The vectors here start from `B_`, so an implementation can check the construction of the element on its own.

```shell
# Test 1 (B_ of the first NUT-00 blinded message vector)
B_: 033b1a9737a40cc3fd9b6af4b723632b76a67a36782596304612a6c2bfb5197e6d
E:  08bbc296f43f185a10d328a09322635a13fdffa369719205748ac8588a33dd66

# Test 2 (B_ of the second NUT-00 blinded message vector)
B_: 029bdf2d716ee366eddf599ba252786c1033f47e230248a4612a5670ab931f1763
E:  7b6233c71b7e9113139cc36d69fa8cc78d6828ef2c5690cb4d839fd84e5c8910

# Test 3 (B_ of the NUT-00 blinded signature vectors)
B_: 02a9acc1e48c25eeeb9289b5031cc57da9fe72f3fe2861d264bdc074209b107ba2
E:  c2d87b1b167d013cf2f0269bc2aebd212ba66b21020cf4e615adcd47f23224d9
```

### Kind separation

The same bytes give a different element under a different kind. The length prefix on the `kind` field guarantees this. A wallet that confused the two kinds would test for an issuance that never happened.

Both vectors below use the bytes `024cce997d3b518f739663b757deaec95bcd9473c30a14ac2fd04023a739d1a725`. That value is the `Y` of `hash_to_curve(0x0000...0000)` above. The first vector reads it as a `B_`, and the second reads it as a `Y`.

```shell
Kind:  blind_signature
State: ""
E:     62c10db24e577ec96363ad4ae34adfe6814ac11f0deacfc08139bc7df6093e06

Kind:  proof_state
State: SPENT
E:     dce02b593be7ddd8abe04bcaf19e35094c67429c21ef5c62ab5550841a603f06
```

### Point widths

A point is 48 bytes on a v3 keyset, and 33 bytes on a pre-v3 one. `len32(id)` therefore separates the two, and one object cannot give the same element under two widths.

The vectors below take `Y` and `B_` of Test 1 of the BLS12-381 round trip in [NUT-00]. Every other vector in this file uses a pre-v3 33-byte point.

```shell
# Y  = 860d58e5aeda1376185436ed96412313424cc079e056d1dab595e6db4c2c9685
#      fec7da052c8db68d88985b75a42388ad                       (G1 compressed)
# B_ = 8e88c5f6a93f653784a66b033a00e52128499e18b095c2a56f080d1c2a937ffc
#      9ef4600804a48d087bbd1f662f6b068f                       (G1 compressed)

Kind:  proof_state
State: SPENT
E:     a6d4836a0443d2b9d2cfdc762e210da3c855a5dcbe89863f5274f5edfab6559b

Kind:  proof_state
State: PENDING
E:     93b94c637e9e704d3751171b9168690552557f483523802afa1d21a0083c79bf

Kind:  blind_signature
State: ""
E:     99c6246f9df444da1aa704c0210991fcb43aa9b458dcad409a46cbec63e986cc
```

## Cases

Seven cases in full, each one from its inputs to its wire form. `words` are the 16 32-bit big-endian words of `SHA256(E || u32be(0)) || SHA256(E || u32be(1))`, in order. `positions` are those words, shifted right by `32 - b`. A mint serves a block as raw bytes, so the `hex` line of each case is its wire form.

### Case 1: a `proof_state` element

```shell
kind:      proof_state
input:     Y = hash_to_curve(0x0000...0000), state SPENT
id:        024cce997d3b518f739663b757deaec95bcd9473c30a14ac2fd04023a739d1a725
state:     5350454e54                                   # "SPENT"
preimage:  43617368755f537461746546696c7465725f76310000000b70726f6f665f737461746500000021024cce997d3b518f739663b757deaec95bcd9473c30a14ac2fd04023a739d1a725000000055350454e54
E:         dce02b593be7ddd8abe04bcaf19e35094c67429c21ef5c62ab5550841a603f06
d0:        35bc6778264f5a0570d3c11653bc97961f31b776b3dcac81132e09be21b88afa
d1:        e8745ba17a260bfe658390ee5c9aa6b51d8ed3b547430af9926b8c97b12859c8
words:     35bc6778 264f5a05 70d3c116 53bc9796 1f31b776 b3dcac81 132e09be 21b88afa
           e8745ba1 7a260bfe 658390ee 5c9aa6b5 1d8ed3b5 47430af9 926b8c97 b12859c8

b:         8          # size 32 bytes
positions: 53, 38, 112, 83, 31, 179, 19, 33, 232, 122, 101, 92, 29, 71, 146, 177
distinct:  16 of 16
popcount:  16 of 256
hex:       0000100542000400010010080400802000002000000050000000000000800000
```

The preimage in fields, for an implementation that checks its length prefixes:

```shell
# 43617368755f537461746546696c7465725f7631  "Cashu_StateFilter_v1"
# 0000000b                                  len32("proof_state")
# 70726f6f665f7374617465                    "proof_state"
# 00000021                                  len32(Y), 33 bytes
# 024cce...1a725                            Y
# 00000005                                  len32("SPENT")
# 5350454e54                                "SPENT"
```

### Case 2: a `mint_quote` element with an empty state

The last length-prefixed field is present and zero. An implementation that omits that field produces a different `E`.

```shell
kind:      mint_quote
input:     quote id 019e6d5a-2347-7000-8afa-051ae571f334, empty state
id:        30313965366435612d323334372d373030302d386166612d303531616535373166333334
state:                                                  # empty, len32 is 00000000
preimage:  43617368755f537461746546696c7465725f76310000000a6d696e745f71756f74650000002430313965366435612d323334372d373030302d386166612d30353161653537316633333400000000
E:         35ed99b8bfd3097979009f605da85c27c11819604b21a78bbed8d8b018d932d8
d0:        0232b60eaf79aaaf8b8ed3327caeeba82546b34226b2b6ee8f79920a1f326c26
d1:        6872bdcd4bb198298acad4aedaa1d1413158ad550fb90365eeade7c279ee3cb4
words:     0232b60e af79aaaf 8b8ed332 7caeeba8 2546b342 26b2b6ee 8f79920a 1f326c26
           6872bdcd 4bb19829 8acad4ae daa1d141 3158ad55 0fb90365 eeade7c2 79ee3cb4

b:         8          # size 32 bytes
positions: 2, 175, 139, 124, 37, 38, 143, 31, 104, 75, 138, 218, 49, 15, 238, 121
distinct:  16 of 16
popcount:  16 of 256
hex:       2001000106004000001000000080004800310000000100000000002000020000
```

### Case 3: a `blind_signature` element

```shell
kind:      blind_signature
input:     B_ of the first NUT-00 blinded message vector, empty state
id:        033b1a9737a40cc3fd9b6af4b723632b76a67a36782596304612a6c2bfb5197e6d
state:                                                  # empty, len32 is 00000000
preimage:  43617368755f537461746546696c7465725f76310000000f626c696e645f7369676e617475726500000021033b1a9737a40cc3fd9b6af4b723632b76a67a36782596304612a6c2bfb5197e6d00000000
E:         08bbc296f43f185a10d328a09322635a13fdffa369719205748ac8588a33dd66
d0:        0c9dddd93e3c41fce20f0d8fee745654a78c2e3c706a9f442e3c0d5a96577740
d1:        60d88399c9ed1d5ab06515ba7e5902958cb740ba349fd8034fe67d6538ec93cd
words:     0c9dddd9 3e3c41fc e20f0d8f ee745654 a78c2e3c 706a9f44 2e3c0d5a 96577740
           60d88399 c9ed1d5a b06515ba 7e590295 8cb740ba 349fd803 4fe67d65 38ec93cd

b:         8          # size 32 bytes
positions: 12, 62, 226, 238, 167, 112, 46, 150, 96, 201, 176, 126, 140, 52, 79, 56
distinct:  16 of 16
popcount:  16 of 256
hex:       0008000000020882000100008000800200080200010080000040000020020000
```

### Case 4: several elements in one bitmap

The five `SPENT` elements of the first section, in the order of that list, inserted into one 128-byte block, where `b` is 10. Position `p` is bit `0x80 >> (p & 7)` of byte `p >> 3`, so position 0 is the most significant bit of byte 0.

Five insertions set 76 of the 1024 bits, and not 80, because some of the 80 positions collide. A collision needs no special code, and `count` is still 5. The block stays open, because `count` is under `C(10)`.

```shell
kind:      proof_state
b:         10         # size 128 bytes
count:     5
elements:  dce02b593be7ddd8abe04bcaf19e35094c67429c21ef5c62ab5550841a603f06
           e0393bc41dee7200865edd731ccf50864194606d81780c69c6b063df5810de45
           7a66c6493f52021a890e14e9c75d3fdabf6614a56aafdeb794d35a50f948af7e
           e813cc139a0a342be273fc1de476e0a2b5bc31fe3f2b465e58d708ef63f23d62
           01cc40295f336f97a9b46fffeb128d4ec4f70a05b5e89fd5e9179d72767f2c14
popcount:  76 of 1024
hex:       00080020400014820048000000000208020000400800100200402200000400200000000400000000000a408000002400000202400000000010800000008001c3000810000480010000c04004001240080800011000080002080100000008000000c0000004000000014400800080000000002004400000000000000085010800
```

`C(128)` is 44, so this block is the open block of its segment at `count` 5, and it is not sealed. No mint uses a 128-byte bitmap in production. These vectors use it because 1024 bits fit on a page.

All five elements match the bitmap. The `PENDING` element of the first `Y` does not match. The test ends at its first probe. For this reason a wallet stops at the first clear bit, and it does not read all 16.

```shell
# Non-member: PENDING element of Y = 024cce99...a725
E:         8baa493d59d4d95de2f2c04cca1eace28bcefbfabc88c1ff4c9f17fe58bf5a7b
positions: 724, 692, 954, 531, 722, 43, 45, 775, 235, 887, 229, 487, 136, 923, 323, 373
p_0:       724          # byte 90, mask 0x08
bit:       0            # clear, so no match after one read
```

### Case 5: two positions of one element that collide

Two of the 16 words of one element can give the same position. The insertion then sets fewer than 16 bits, counts one time, and needs no special code. The element is Test 3 of the first section.

```shell
E:         7a66c6493f52021a890e14e9c75d3fdabf6614a56aafdeb794d35a50f948af7e
d0:        0e030de234931ee35453398a9f06c48abb39dd7afd15f5200685b5c070ced8c9
d1:        947762e9f9f0cbb8d35e911c895cfb0b9c681fbe84e612730857bbb1d36837f8
words:     0e030de2 34931ee3 5453398a 9f06c48a bb39dd7a fd15f520 0685b5c0 70ced8c9
           947762e9 f9f0cbb8 d35e911c 895cfb0b 9c681fbe 84e61273 0857bbb1 d36837f8

b:         8          # size 32 bytes
positions: 14, 52, 84, 159, 187, 253, 6, 112, 148, 249, 211, 137, 156, 132, 8, 211
distinct:  15 of 16    # w_10 and w_15 both give 211
count:     1
popcount:  15 of 256
hex:       0282000000000800000008000000800008400809000000100000100000000044

# The same element at wider b, for the point at which the collision disappears
b:         9    distinct: 15 of 16    # both give 422
b:         10   distinct: 15 of 16    # both give 845
b:         11   distinct: 16 of 16
```

### Capacity

Capacity is the number of insertions at which about one half of the bits are set, and it is the count at which a block seals. The NUT gives it as the integer expression `floor(size * 693147 / 2000000)` in the byte length of one bitmap, so every implementation seals at the same count. These rows are that expression, evaluated. The size divided by the capacity is 2.89 bytes for each insertion on every row.

```shell
size        capacity     bytes per insertion
32         11           2.91
128        44           2.91
512        177          2.89
4096       1419         2.89
32768      11356        2.89
131072     45426        2.89
524288     181704       2.89
4194304    1453634      2.89
8388608    2907269      2.89
```

The old form of this expression took the bit exponent `b`, where `size` is `2^b / 8`, and it gives the same value for all 19 sizes.

### Rotation and retention

A block seals at its capacity, and not at a time. The rows below are an observation at an assumed rate: at `R` insertions a day, a sequence rotates every `capacity / R` days. At a size of 131072 bytes:

```shell
insertions/day    rotation         retained per year
1,000             every 45 days    1 MB
10,000            every 5 days     11 MB
100,000           every 10.9 h     105 MB
1,000,000         every 1.1 h      1.1 GB
```

One size cannot serve that whole range, and this is the reason a mint sets `size` for each kind. The example below takes, for each kind, the smallest size whose capacity holds one day of the insertions of that kind. A mint with one million proof state changes a day therefore runs:

```shell
kind               insertions/day    size        rotation
proof_state        1,000,000         4194304     every 1.5 days
blind_signature    1,000,000         4194304     every 1.5 days
mint_quote         5,000             32768       every 2.3 days
melt_quote         100               512         every 1.8 days
```

Those insertions use about 5.8 MB a day in bitmaps. One sequence over the same insertions would publish about the same number of bytes. The share of a wallet changes. A wallet that follows proof states only takes about 2.9 MB a day. A wallet that follows melt quotes only takes under 300 bytes.

### The backfill at migration

A mint inserts the history of a kind before it advertises that kind. The backfill of `blind_signature` is one element for each `B_` that `POST /v1/restore` can still return, and the backfill of `proof_state` is one `SPENT` element for each proof that `POST /v1/checkstate` reports as `SPENT`. The quote kinds take no backfill.

This mint migrates at 1737030357 and runs both recovery kinds at a size of 4194304 bytes, where the capacity is 1453634.

```shell
kind               records     sealed by the backfill   open block after it
blind_signature    2000000     height 0                 height 1, count 546366
proof_state        1200000     none                     height 0, count 1200000
melt_quote         0           none                     height 0, count 0

# The open block of each kind at the end of the backfill. The occupancy is
# the expectation 1 - exp(-16 * count / 2^25).
kind               count       occup.    estimated false positive
blind_signature    546366      0.2294    1 in 1.7e10
proof_state        1200000     0.4357    1 in 592490
```

After the backfill, `blind_signature` holds height 0 as a sealed block and height 1 as the open block, and both carry the start of the migration, because the backfill seals height 0 and opens height 1 in the same moment. `proof_state` holds 1200000 backfill elements, which is under the capacity, so its height 0 is still the open block.

A wallet whose seed predates 1737030357 starts at height 0 in every sequence, because no height has a start before that time.

### Occupancy at capacity

The occupancy and the estimated false-positive probability against `count`, at a size of 131072 bytes. Every insertion here is a different element, and its positions do not collide. The probability is `f^16` in the occupancy `f`. The occupancy column is the expectation `1 - exp(-16 * count / 2^b)`. A wallet does not use that expectation. It takes the popcount of the bitmap that it holds, divides the popcount by `2^b`, and raises the result to the sixteenth power.

```shell
count      expected occup.  estimated false positive
4542       0.0670           1 in 6.1e18
13628      0.1877           1 in 4.2e11
45426      0.5000           1 in 65536          # capacity, 2^-16
60050      0.6000           1 in 3545
90852      0.7500           1 in 100
```

A bitwise OR can merge two blocks of the same size, but the seal near an occupancy of one half makes that merge useless. The result is a correct filter over the union at an occupancy of 0.75, which is one false positive in 100.

### A repeated insertion

A mint that restarts can apply an element that it applied before. The bitmap does not change, and `count` grows by one. The vector uses the five-element bitmap of Case 4, and it inserts the first of those elements a second time into that 128-byte bitmap.

```shell
E:     dce02b593be7ddd8abe04bcaf19e35094c67429c21ef5c62ab5550841a603f06
b:     10             # size 128 bytes
count: 5 before, 6 after

# The bitmap and its digest do not change.
popcount: 76 before, 76 after
digest:   08ef0f95ad8640f0d5f845b36fed384b7c734c1cfb0ed829ed05593a587da4a1
          before and after

# count 6 still seals at the capacity of a 128-byte bitmap, which is 44. An
# inflated count seals the block earlier, which lowers the occupancy.
```

A mint that does not know where it stopped therefore replays more of its backlog than it needs. No wallet can see the difference, because the mint publishes no `count`.

### The restore scan

A restore tests two elements for each candidate against every block. The `blind_signature` element of `B_` shows whether the mint signed it. The `SPENT` element of `Y` ranks the proofs that came back. Both tests use the match procedure without a change. Across one year of blocks, with one block for each day, at a probability of 2^-16:

```shell
candidates scanned    expected spurious issuance matches
1,000                 5.6
10,000                55.7
100,000               556.9

live proofs held      expected spurious SPENT matches
50                    0.3
500                   2.8
```

Each false issuance match adds one entry to the restore request, and the mint answers that entry with nothing. The second table is the reason a `SPENT` match **MUST NOT** delete a proof.

### The segment message

A mint signs one sealed segment at a time. `M` is the SHA-256 of the domain separated label of the segment, a digest over its timestamps, and the digest of its whole body. The scheme is BIP-340 over secp256k1, and the signature is over those 32 bytes.

```
offsets_digest = SHA256(u64be(offsets[0]) || ... || u64be(offsets[n-1]))

M = SHA256(DOMAIN_SEPARATOR_SEGMENT
           || len32(kind) || kind
           || u32be(index) || u32be(size) || u32be(n)
           || offsets_digest || digest)
```

The bodies below are not real bitmaps. The body of segment `index` is `size * n` bytes, and every byte of it is `index`, so an implementation reproduces each digest without a filter. These are the three segments of the example in the NUT: `kind` is `proof_state` and `size` is 32768 throughout, which holds `C(32768)` of 11356 insertions in each block.

```shell
index  size   n  body      every byte  offsets
0      32768  3  98304 B   0x00        1797000000, 1797000195, 1797000390
1      32768  3  98304 B   0x01        1797000585, 1797000780, 1797000975
2      32768  1  32768 B   0x02        1797001170

index 0
  digest         3a3ed164e42500a1c5b2d0093f0a813d27dc50d038f330cc100a7e70ece2e6e4
  offsets_digest 0dacd79e561163a8204f689da50dbe14a51a6d64094bfa22694fe97940bec705
  M              79c9ab5ed4d5ff32dbf22402c1262df1ed712d53588ae7e6826ee0c600fbc494

index 1
  digest         c8f2a5919994411801e785d8b55413be5f16fdbee769311b2c2877bd3b868b56
  offsets_digest 86416a7cd87fb9e1fc35d1eea5e35ed16bc5e074d15f99d0bbb4bfa0d24d4424
  M              5cdea6b41fe52e6157ecc3d18001909633725081682545744066c9274545053f

index 2
  digest         62cf8692ad10b68267c76eea240b82b5c74ac85a73885f361f95dd5fd4717018
  offsets_digest ca4db3c4694453bc45d654081bafb4f66d300726fe7fc16578a93f85ab5c5ec8
  M              b52428dc540792f64736de59bb85dc7a541684e566851d903d3a274066226c7a
```

Segment 2 is the newest segment of the example, so the mint publishes no signature for it yet. Its `M` is here because that segment seals later, and the mint then signs that value for the body at the same index.

The message of segment 0, field by field:

```shell
43617368755f537461746546696c7465725f5365676d656e745f7631  "Cashu_StateFilter_Segment_v1"
0000000b                                                  len32("proof_state")
70726f6f665f7374617465                                    "proof_state"
00000000                                                  u32be(0)      index
00008000                                                  u32be(32768)  size
00000003                                                  u32be(3)      n
0dacd79e...c705                                           offsets_digest
3a3ed164...e6e4                                           digest of the body

M: 79c9ab5ed4d5ff32dbf22402c1262df1ed712d53588ae7e6826ee0c600fbc494
```

The label is what stops a swap. Each line below takes the body and the timestamps of segment 1 and changes one field:

```shell
as published: index 1, size 32768, n 3, proof_state
  -> 5cdea6b41fe52e6157ecc3d18001909633725081682545744066c9274545053f
index 0
  -> a34d8fde31c34ec95393e3c6b771f9922e4ef10e629afb7d886f36d36aa94d34
size 65536
  -> 8343994a531e658d038d0e2483bd5acbdd5e03f154583b6b0022ddb62409acb8
every offset one second later
  -> 0173cf7db056f0b9c47177e56d6e2401bd515b99e8e8e1f780cb6fb46dec8d4a
kind melt_quote
  -> a7c2ee031dec359ad0d7095501d903d42b60f3999412a1803f66e484ab814e8d
```

`size` and `n` are in the message because they say where each bitmap of the body starts and ends. A wallet that accepted a wrong value for either one would read the wrong bits of a body that the mint did sign. `offsets_digest` is there because a mirror that serves the right bytes against wrong timestamps makes a wallet date every match in that segment wrongly.

### Range arithmetic

`size` is the stride of a body, so block `i` is bytes `i * size` through `i * size + size - 1`. These are the blocks of the three segments above, at `size` 32768.

```shell
segment  n  body      block  byte range         Range header
0        3  98304 B   0      0 .. 32767         bytes=0-32767
0        3  98304 B   1      32768 .. 65535     bytes=32768-65535
0        3  98304 B   2      65536 .. 98303     bytes=65536-98303
2        1  32768 B   0      0 .. 32767         bytes=0-32767

# A wallet that holds the first k bitmaps of the newest segment asks for the
# tail from byte k * size, with an open-ended range:
k = 2, size 32768                          bytes=65536-
```

A ranged read of a sealed body carries no proof, because the `digest` of the entry covers the whole body. A ranged read of the newest body gives up nothing, because no signature covers that segment until it seals.

## Reference implementation

This code is not normative. It reproduces every value in this document.

```python
import hashlib, struct

DS = b"Cashu_StateFilter_v1"
DS_SEGMENT = b"Cashu_StateFilter_Segment_v1"
K = 16

def l32(x):
    return struct.pack(">I", len(x))

def preimage(kind, idb, state):
    kb = kind.encode()
    sb = state.encode() if isinstance(state, str) else state
    return DS + l32(kb) + kb + l32(idb) + idb + l32(sb) + sb

def element(kind, idb, state):
    return hashlib.sha256(preimage(kind, idb, state)).digest()

def words(E):
    W = (hashlib.sha256(E + struct.pack(">I", 0)).digest()
         + hashlib.sha256(E + struct.pack(">I", 1)).digest())
    return [struct.unpack(">I", W[i * 4:i * 4 + 4])[0] for i in range(K)]

def positions(E, b):
    return [w >> (32 - b) for w in words(E)]

def new_bitmap(b):
    return bytearray((1 << b) // 8)

def insert(bm, E, b):
    """One insertion operation. Increments count by one whatever it sets."""
    for p in positions(E, b):
        bm[p >> 3] |= 0x80 >> (p & 7)

def test(bm, E, b):
    return all(bm[p >> 3] & (0x80 >> (p & 7)) for p in positions(E, b))

def capacity(size):
    """size is the byte length of one bitmap."""
    return (size * 693147) // 2000000

def offsets_digest(offsets):
    return hashlib.sha256(b"".join(struct.pack(">Q", t) for t in offsets)).digest()

def segment_message(kind, index, size, offsets, digest):
    """digest is SHA256 of the whole segment body, as raw bytes."""
    kb = kind.encode()
    m = (DS_SEGMENT + l32(kb) + kb
         + struct.pack(">III", index, size, len(offsets))
         + offsets_digest(offsets) + digest)
    return hashlib.sha256(m).digest()
```

`segment_message` returns the 32 bytes that the mint signs for one sealed segment. A BIP-340 signature over them needs a secp256k1 library, which this script does not use, so the vectors above stop at `M`. Any BIP-340 implementation signs and verifies those 32 bytes against the `pubkey` of the mint.

[NUT-00]: ../00.md
[NUT-13]: ../13.md
