# NUT-XX Test Vectors

These vectors are normative. They cover the construction of an element, the derivation of a position, the layout of a bitmap, the backfill at migration, and the message and the signature of a segment. The reference script at the end of this file produces every value below, except the two signatures, which need a secp256k1 library. An implementation can therefore generate this document again, and it does not need to trust it.

### Element derivation

An element commits to the kind, the identifier and the new state of an object. The preimage is one text string, and a colon joins its four fields. The constant domain separator `Cashu_StateFilter_v1` comes first.

The `Y` values below are the outputs of the hash-to-curve function in [NUT-00]. These vectors therefore chain onto the test vectors of NUT-00.

```shell
# Test 1 (proof_state, Y of hash_to_curve(0x0000...0000))
Y:     024cce997d3b518f739663b757deaec95bcd9473c30a14ac2fd04023a739d1a725
E:     854189c2e3ce0ac74abe4060892f0f9829e5486824f2e575f30e27cb12803d67 # state SPENT

# Test 2 (proof_state, Y of hash_to_curve(0x0000...0001))
Y:     022e7158e11c9506f1aa4248bf531298daa7febd6194f003edcd9b93ade6253acf
E:     40718ee133db1bfc820d0a45cb850cd461331ec2310286edec338c371311d30c # state SPENT

# Test 3 (proof_state, Y of hash_to_curve(0x0000...0002))
Y:     026cdbe15362df59cd1dd3c9c11de8aedac2106eca69236ecd9fbe117af897be4f
E:     9bd2293d608f1da40ad4b4a959cce79ccc9ea5490f080e5968ef734da9cbe2dc # state SPENT

# Test 4 (proof_state, Y of the NUT-07 example)
Y:     02599b9ea0a1ad4143706c2a5a4a568ce442dd4313e1cf1f7f0b58a317c1a355ee
E:     0e39da56bc2ff7fdbe03d2a932fe100d2ce42381ac8cb5f01260d638ffb06381 # state SPENT

# Test 5 (proof_state, Y of the NUT-17 example)
Y:     02e208f9a78cd523444aadf854a4e91281d20f67a923d345239c37f14e137c7c3d
E:     fdcd34093eeff2e27efd34b20c5a143be76430a5a55fd5ce0b44569b0372faca # state SPENT
```

### State separation

The same `Y` gives a different element for each state. A wallet computes one candidate for each state that it wants to detect. This section lists `UNSPENT`, because a proof that returns to `UNSPENT` after `PENDING` is an insertion event. The `UNSPENT` state that issuance creates is not an insertion event.

```shell
# All three use Y = 024cce997d3b518f739663b757deaec95bcd9473c30a14ac2fd04023a739d1a725
UNSPENT: 23b138e15d74e3223620daa9bf9582badf255b0c8560452d927886dd2af9c280
PENDING: c66592cde01ef7e64182267baa80f84b4b410b7ce0b75d00031036a03570ed22
SPENT:   854189c2e3ce0ac74abe4060892f0f9829e5486824f2e575f30e27cb12803d67
```

### Quote elements

All of the vectors below use the quote ID `019e6d5a-2347-7000-8afa-051ae571f334`. The first four share that ID, and they differ only by `kind` and `state`. The colons in the preimage must keep those two fields apart. A kind carries no payment method, so these vectors hold for BOLT11, BOLT12 and onchain.

```shell
# Test 1 (mint quote: state is the empty string)
Kind:  mint_quote
State: ""
E:     8116fc23262a35570d879afa3621a035f53061d609677dbd5d341b6bc55532bd

# Test 2 (melt quote states)
Kind:  melt_quote
E:     46750046a36d733475ee33b22c1024c907403fb9c5905b7755dbc87d840764df # state UNPAID
E:     e7386a28ac76d8191af42e0789c36310b1b9bac2697fdd42c14ca0fbe7d08752 # state PENDING
E:     d79eb3fefc9641effce1c3ec776b66702c9d656f87c1a636bb7cb85b6b34fbd1 # state PAID

# Test 3 (the quote id is hashed verbatim: uppercasing it changes the element,
#         so implementations must not normalize case)
Kind:  mint_quote
Quote: 019E6D5A-2347-7000-8AFA-051AE571F334
E:     81e9ea5d08e776041195f0d721332215b77f5ac9d07a4c61010f90854b54e338

# Test 4 (a point is hex in the preimage, and that hex is lowercase. An
#         implementation that uppercases it computes an element that no
#         mint inserts, so it finds no match at all.)
Kind:  proof_state
State: SPENT
Id:    024CCE997D3B518F739663B757DEAEC95BCD9473C30A14AC2FD04023A739D1A725
E:     e78e7e94bd1a26a8214de89f33dc86e1a0cddce1887587e2b54d24673eb34178
```

The state field of a mint quote is empty. Each change of one quote after its creation therefore inserts the same `E`, and each of those insertions adds one to `count`.

### Blind signature elements

A `blind_signature` element commits to the kind, the blinded message `B_` and an empty state. The `B_` values below are the outputs of the blinding step in [NUT-00], so these vectors chain onto the test vectors of NUT-00. [NUT-13][NUT-13] and [NUT-00][NUT-00] define the derivation from a seed to `B_`, and their own vectors cover it. The vectors here start from `B_`, so an implementation can check the construction of the element on its own.

```shell
# Test 1 (B_ of the first NUT-00 blinded message vector)
B_: 033b1a9737a40cc3fd9b6af4b723632b76a67a36782596304612a6c2bfb5197e6d
E:  adf39dd9a9cca5def5ed9b0b2437b5821d48b6f452297e7fa0ce359c5cd56f72

# Test 2 (B_ of the second NUT-00 blinded message vector)
B_: 029bdf2d716ee366eddf599ba252786c1033f47e230248a4612a5670ab931f1763
E:  c694a6b6a52102bf98d5516d1849f02b02e7e60e69223daa6579238dfabb8abf

# Test 3 (B_ of the NUT-00 blinded signature vectors)
B_: 02a9acc1e48c25eeeb9289b5031cc57da9fe72f3fe2861d264bdc074209b107ba2
E:  753cb3a244a21a7709f2bd4caad4d18958539704d7283b6db43a0800d1b68362
```

### Kind separation

The same identifier gives a different element under a different kind, because the `kind` field is its own field of the preimage. A wallet that confused the two kinds would test for an issuance that never happened.

Both vectors below use the identifier `024cce997d3b518f739663b757deaec95bcd9473c30a14ac2fd04023a739d1a725`. That value is the `Y` of `hash_to_curve(0x0000...0000)` above. The first vector reads it as a `B_`, and the second reads it as a `Y`.

```shell
Kind:  blind_signature
State: ""
E:     70e21b5b87b705ec0207d65ecf888e9a6b5dc1f75d3ddc8e9c8a3f2afed24909

Kind:  proof_state
State: SPENT
E:     854189c2e3ce0ac74abe4060892f0f9829e5486824f2e575f30e27cb12803d67
```

### Point widths

A point is 48 bytes on a v3 keyset, and 33 bytes on a pre-v3 one, so its hex is 96 characters and 66 characters. The `id` field therefore separates the two, and one object cannot give the same element under two widths.

The vectors below take `Y` and `B_` of Test 1 of the BLS12-381 round trip in [NUT-00]. Every other vector in this file uses a pre-v3 33-byte point.

```shell
# Y  = 860d58e5aeda1376185436ed96412313424cc079e056d1dab595e6db4c2c9685
#      fec7da052c8db68d88985b75a42388ad                       (G1 compressed)
# B_ = 8e88c5f6a93f653784a66b033a00e52128499e18b095c2a56f080d1c2a937ffc
#      9ef4600804a48d087bbd1f662f6b068f                       (G1 compressed)

Kind:  proof_state
State: SPENT
E:     4a3c25b35d8d22be35423a586b950f35dbed36369488bef086d9a7773997da49

Kind:  proof_state
State: PENDING
E:     99a06d9c987f4c42ef8ea6154015b747671d470045dd061e3241764c20d80b64

Kind:  blind_signature
State: ""
E:     a25bbeec80e9339b888d0e2c96adadc1c208007c4959998550d1d85a08802d2b
```

## Cases

Seven cases in full, each one from its inputs to its wire form. `words` are the 16 32-bit big-endian words of `SHA256(utf8(hex(E) ":0")) || SHA256(utf8(hex(E) ":1"))`, in order. `positions` are those words, shifted right by `32 - b`. A mint serves a block as raw bytes, so the `hex` line of each case is its wire form.

### Case 1: a `proof_state` element

```shell
kind:      proof_state
input:     Y = hash_to_curve(0x0000...0000), state SPENT
id:        024cce997d3b518f739663b757deaec95bcd9473c30a14ac2fd04023a739d1a725
state:     SPENT
preimage:  Cashu_StateFilter_v1:proof_state:024cce997d3b518f739663b757deaec95bcd9473c30a14ac2fd04023a739d1a725:SPENT
E:         854189c2e3ce0ac74abe4060892f0f9829e5486824f2e575f30e27cb12803d67
d0:        6fdb61863e74c137b12dbe0e75992d497960b597ebee487c5e3e25fc7c25bee0
d1:        d9b480dc73327a179550909e421b1beccfabc379ffbaec9ea50690536190f664
words:     6fdb6186 3e74c137 b12dbe0e 75992d49 7960b597 ebee487c 5e3e25fc 7c25bee0
           d9b480dc 73327a17 9550909e 421b1bec cfabc379 ffbaec9e a5069053 6190f664

b:         8          # size 32 bytes
positions: 111, 62, 177, 117, 121, 235, 94, 124, 217, 115, 149, 66, 207, 255, 165, 97
distinct:  16 of 16
popcount:  16 of 256
hex:       0000000000000002200000024001144800000400040040000001004000100001
```

The preimage in fields, for an implementation that checks the delimiter:

```shell
# Cashu_StateFilter_v1    the domain separator
# proof_state             kind
# 024cce...1a725          id, which is hex(Y)
# SPENT                   state
```

### Case 2: a `mint_quote` element with an empty state

The last field is present and empty, and the colon before it stays. An implementation that drops that colon produces a different `E`.

```shell
kind:      mint_quote
input:     quote id 019e6d5a-2347-7000-8afa-051ae571f334, empty state
id:        019e6d5a-2347-7000-8afa-051ae571f334
state:                                                  # empty
preimage:  Cashu_StateFilter_v1:mint_quote:019e6d5a-2347-7000-8afa-051ae571f334:
E:         8116fc23262a35570d879afa3621a035f53061d609677dbd5d341b6bc55532bd
d0:        c305e18e29917ffb6d62479fff5725db7f128aa1c67b621ddb94ac106542acaf
d1:        f829af38b292fea0934ea2192c61e6aab79fd1207bfca76fec99dfcdfdbcd56c
words:     c305e18e 29917ffb 6d62479f ff5725db 7f128aa1 c67b621d db94ac10 6542acaf
           f829af38 b292fea0 934ea219 2c61e6aa b79fd120 7bfca76f ec99dfcd fdbcd56c

b:         8          # size 32 bytes
positions: 195, 41, 109, 255, 127, 198, 219, 101, 248, 178, 147, 44, 183, 123, 236, 253
distinct:  16 of 16
popcount:  16 of 256
hex:       0000000000480000000000000404001100001000000021001200001000080085
```

### Case 3: a `blind_signature` element

```shell
kind:      blind_signature
input:     B_ of the first NUT-00 blinded message vector, empty state
id:        033b1a9737a40cc3fd9b6af4b723632b76a67a36782596304612a6c2bfb5197e6d
state:                                                  # empty
preimage:  Cashu_StateFilter_v1:blind_signature:033b1a9737a40cc3fd9b6af4b723632b76a67a36782596304612a6c2bfb5197e6d:
E:         adf39dd9a9cca5def5ed9b0b2437b5821d48b6f452297e7fa0ce359c5cd56f72
d0:        aaefde5a988c7c338182e10cc9ae0d00d4bca13d511ad0e73be1e26c69aeefce
d1:        505fbcecec24e1592ae5a289f15d9e8502f409f0b961afc52aeb2a95ab804b06
words:     aaefde5a 988c7c33 8182e10c c9ae0d00 d4bca13d 511ad0e7 3be1e26c 69aeefce
           505fbcec ec24e159 2ae5a289 f15d9e85 02f409f0 b961afc5 2aeb2a95 ab804b06

b:         8          # size 32 bytes
positions: 170, 152, 129, 201, 212, 81, 59, 105, 80, 236, 42, 241, 2, 185, 42, 171
distinct:  15 of 16    # w_10 and w_14 both give 42
popcount:  15 of 256
hex:       20000000002000100000c0000040000040000080003000400040080000084000
```

Two words of this element give one position at this width. That costs no code, and Case 5 follows one such element to the width at which its collision disappears.

### Case 4: several elements in one bitmap

The five `SPENT` elements of the first section, in the order of that list, inserted into one 128-byte block, where `b` is 10. Position `p` is bit `0x80 >> (p & 7)` of byte `p >> 3`, so position 0 is the most significant bit of byte 0.

Five insertions set 79 of the 1024 bits, and not 80, because two of the 80 positions collide. A collision needs no special code, and `count` is still 5. The block stays open, because `count` is under `C(10)`.

```shell
kind:      proof_state
b:         10         # size 128 bytes
count:     5
elements:  854189c2e3ce0ac74abe4060892f0f9829e5486824f2e575f30e27cb12803d67
           40718ee133db1bfc820d0a45cb850cd461331ec2310286edec338c371311d30c
           9bd2293d608f1da40ad4b4a959cce79ccc9ea5490f080e5968ef734da9cbe2dc
           0e39da56bc2ff7fdbe03d2a932fe100d2ce42381ac8cb5f01260d638ffb06381
           fdcd34093eeff2e27efd34b20c5a143be76430a5a55fd5ce0b44569b0372faca
popcount:  79 of 1024
hex:       00100004001180040010200000400022080000000400001000040000804000441080030000001001000200010c1022808200000800000041000802008420801000000010001000024004040200020004000008000000080018060400000000040000000040000002200000001200020000020000000109000008001000184042
```

`C(128)` is 44, so this block is the open block of its segment at `count` 5, and it is not sealed. No mint uses a 128-byte bitmap in production. These vectors use it because 1024 bits fit on a page.

All five elements match the bitmap. The `PENDING` element of the first `Y` does not match. The test ends at its first probe. For this reason a wallet stops at the first clear bit, and it does not read all 16.

```shell
# Non-member: PENDING element of Y = 024cce99...a725
E:         c66592cde01ef7e64182267baa80f84b4b410b7ce0b75d00031036a03570ed22
positions: 916, 432, 796, 412, 686, 67, 749, 631, 397, 377, 106, 114, 188, 493, 506, 20
p_0:       916          # byte 114, mask 0x08
bit:       0            # clear, so no match after one read
```

### Case 5: two positions of one element that collide

Two of the 16 words of one element can give the same position. The insertion then sets fewer than 16 bits, counts one time, and needs no special code. The element is Test 3 of the first section.

```shell
E:         9bd2293d608f1da40ad4b4a959cce79ccc9ea5490f080e5968ef734da9cbe2dc
d0:        979bc2918fafa98f074315c74fc4ed19538dfdcffc77ab8ab0f527c49ba1d6b2
d1:        1a617acf2ed6b8d5595fa7a3dd812567783c6208d8da5ae1592200293a559ae8
words:     979bc291 8fafa98f 074315c7 4fc4ed19 538dfdcf fc77ab8a b0f527c4 9ba1d6b2
           1a617acf 2ed6b8d5 595fa7a3 dd812567 783c6208 d8da5ae1 59220029 3a559ae8

b:         8          # size 32 bytes
positions: 151, 143, 7, 79, 83, 252, 176, 155, 26, 46, 89, 221, 120, 216, 89, 58
distinct:  15 of 16    # w_10 and w_14 both give 89
count:     1
popcount:  15 of 256
hex:       0100002000020020000110400000008000010110000080000000008400000008

# The same element at wider b, for the point at which the collision disappears
b:         9    distinct: 15 of 16    # both give 178
b:         10   distinct: 16 of 16
```

### Case 6: the two ends of the size range

`b` runs from 8, at a size of 32 bytes, to 26, at a size of 8,388,608 bytes, so the shift of `32 - b` runs from 24 down to 6. Both rows take the element of Case 1 and the same 16 words, and they differ by the shift alone.

```shell
E:         dce02b593be7ddd8abe04bcaf19e35094c67429c21ef5c62ab5550841a603f06

b:         8          # size 32 bytes, shift 24
positions: 111, 62, 177, 117, 121, 235, 94, 124, 217, 115, 149, 66, 207, 255, 165, 97
distinct:  16 of 16
p_0:       byte 13, bit mask 0x01

b:         26         # size 8388608 bytes, shift 6
positions: 29322630, 16372484, 46446328, 30827701, 31818454, 61847841, 24705175,
           32544507, 57070083, 30198248, 39141954, 17329263, 54439693, 67038130,
           43260481, 25576409
distinct:  16 of 16
p_0:       byte 3665328, bit mask 0x02
```

A wallet that tests segments at two sizes derives the words one time and shifts them again for each size.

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
E:     854189c2e3ce0ac74abe4060892f0f9829e5486824f2e575f30e27cb12803d67
b:     10             # size 128 bytes
count: 5 before, 6 after

# The bitmap and its digest do not change.
popcount: 79 before, 79 after
digest:   033d3a875a35820506c23698cb4b15dfa6ff945ab90998a9b9165e16ec9647e0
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

A mint signs one sealed segment at a time. `M` is the SHA-256 of one text string: the domain separated label of the segment, its timestamps, and the hex of the digest of its whole body. The scheme is BIP-340 over secp256k1, and the signature is over those 32 bytes.

```
M = SHA256(utf8(DOMAIN_SEPARATOR_SEGMENT ":" kind ":" index ":" size ":" times ":" hex(digest)))
```

`times` is every timestamp of the segment, in order, as decimal text, with a comma between two of them.

The bodies below are not real bitmaps. The body of segment `index` is `size` multiplied by the number of blocks, and every byte of it is `index`, so an implementation reproduces each digest without a filter. The `n` column below is that number of blocks. `M` carries no field for it, because the list of timestamps holds one entry for each block. These are the three segments of the example in the NUT: `kind` is `proof_state` and `size` is 32768 throughout, which holds `C(32768)` of 11356 insertions in each block.

```shell
index  size   n  body      every byte  offsets
0      32768  3  98304 B   0x00        1797000000, 1797000195, 1797000390
1      32768  3  98304 B   0x01        1797000585, 1797000780, 1797000975
2      32768  1  32768 B   0x02        1797001170

index 0
  digest  3a3ed164e42500a1c5b2d0093f0a813d27dc50d038f330cc100a7e70ece2e6e4
  M       dfcd47b4b4e61594fc8b6eaaec42e4a3fd7fd126ddb1385b3ef7dcdbe94d5de2

index 1
  digest  c8f2a5919994411801e785d8b55413be5f16fdbee769311b2c2877bd3b868b56
  M       c8c545a4da264063290e8d06fda6641d22cf13521c686e4b42e308d895b9649d

index 2
  digest  62cf8692ad10b68267c76eea240b82b5c74ac85a73885f361f95dd5fd4717018
  M       1467ece1404f57a7ba9a0a5fe556f338fbddf76941d9869e6c630cb7fd209113
```

Segment 2 is the newest segment of the example, so the mint publishes no signature for it yet. Its `M` is here because that segment seals later, and the mint then signs that value for the body at the same index.

The preimage of segment 0 in full, then the same string in fields:

```shell
Cashu_StateFilter_Segment_v1:proof_state:0:32768:1797000000,1797000195,1797000390:3a3ed164e42500a1c5b2d0093f0a813d27dc50d038f330cc100a7e70ece2e6e4

# Cashu_StateFilter_Segment_v1                the domain separator
# proof_state                                 kind
# 0                                           index
# 32768                                       size
# 1797000000,1797000195,1797000390            times
# 3a3ed164...e6e4                             hex of the digest of the body

M: dfcd47b4b4e61594fc8b6eaaec42e4a3fd7fd126ddb1385b3ef7dcdbe94d5de2
```

The label is what stops a swap. Each line below takes the body and the timestamps of segment 1 and changes one field:

```shell
as published: index 1, size 32768, proof_state
  -> c8c545a4da264063290e8d06fda6641d22cf13521c686e4b42e308d895b9649d
index 0
  -> b3cf3c2d84d505e1f9f73258af1204be2821c0de8015abbc7ded33781401cff0
size 65536
  -> b4b67cfecc79649fc1173a153a1e9244be350c3dcfc1437f246e4a0ffa4a409a
every offset one second later
  -> 065dbfa98c2251408c46b482f1bb2b1cb81508efe702b8d4db7eb597b99a5d0c
kind melt_quote
  -> c05c278e852fc722cea657bd674878036e48dee4a0c03eb1e563295ffa086877
the last offset dropped, so two blocks and not three
  -> e620d69da82776b9e969daf49a4a305d608d1a2baa1dd113ad33403138d0f5dd
```

`size` is in the message because, with the number of timestamps, it says where each bitmap of the body starts and ends. A wallet that accepted a wrong `size` would read the wrong bits of a body that the mint did sign. `times` is there because a mirror that serves the right bytes against wrong timestamps makes a wallet date every match in that segment wrongly. The number of blocks needs no field of its own, because `times` holds one timestamp for each block.

### A signature over a segment message

The section above stops at `M`, because the reference script uses no secp256k1 library. This section carries two signatures in full, so an implementation can test its verifier from end to end. The key is the mint private key `k` of the [NUT-00] vectors, and a mint publishes its public form as `pubkey` in [NUT-06].

```shell
seckey:  930c88ad9dc8531c147862d4ef9c0981200ff1f510c0a9e1c024db725a1d56c6
pubkey:  0240c186f3e19f6f8cd00db81c5266d5c74ddca48ff848efd0e3e125b2846f30d9
x-only:  40c186f3e19f6f8cd00db81c5266d5c74ddca48ff848efd0e3e125b2846f30d9
aux:     0000000000000000000000000000000000000000000000000000000000000000

# segment 0 of the example above
M:       dfcd47b4b4e61594fc8b6eaaec42e4a3fd7fd126ddb1385b3ef7dcdbe94d5de2
sig:     7b4255a8d9f9ac0e9711ef2f63bf9bc33dd78fec833ef35882c1bb43053d73ed
         b35ce8bb17715dfb72fa65defdec1a5f0de767d0248a1293cbe943455ab2acdd

# segment 1 of the example above
M:       c8c545a4da264063290e8d06fda6641d22cf13521c686e4b42e308d895b9649d
sig:     ab9f6f4dec82a483bc828ed63f74c3f617c7e0b88c33780fe1d50b3e6af36086
         88312c2fcfe1b14fbb124791a176d4c3645e9cf71fd3b8a571d92e3524fe5ad0
```

`x-only` is `pubkey` without its prefix byte, and a wallet verifies against that form. Each signature is `R.x` and `s`, 32 bytes each, and the two lines of each `sig` above are one 64-byte value.

`aux` is the auxiliary randomness of the BIP-340 signing step, and it is 32 zero bytes here, so any BIP-340 implementation reproduces both signatures. A verifier reads `x-only`, `M` and the signature only, and the auxiliary randomness has no part in it.

The signature of segment 0 against the `M` of segment 1 fails, and the reverse fails too. A verifier that accepts either one accepts a body that the mint signed for another index.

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
import hashlib

DS = "Cashu_StateFilter_v1"
DS_SEGMENT = "Cashu_StateFilter_Segment_v1"
K = 16

def preimage(kind, id, state):
    """id is hex for a point and the quote ID itself for a quote kind."""
    return ":".join([DS, kind, id, state])

def element(kind, id, state):
    return hashlib.sha256(preimage(kind, id, state).encode()).digest()

def words(E):
    h = E.hex()
    W = (hashlib.sha256((h + ":0").encode()).digest()
         + hashlib.sha256((h + ":1").encode()).digest())
    return [int.from_bytes(W[i * 4:i * 4 + 4], "big") for i in range(K)]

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

def popcount(bm):
    return sum(bin(byte).count("1") for byte in bm)

def capacity(size):
    """size is the byte length of one bitmap."""
    return (size * 693147) // 2000000

def segment_message(kind, index, size, offsets, digest):
    """digest is SHA256 of the whole segment body, as raw bytes."""
    times = ",".join(str(t) for t in offsets)
    m = ":".join([DS_SEGMENT, kind, str(index), str(size), times, digest.hex()])
    return hashlib.sha256(m.encode()).digest()
```

Three rules of the NUT are visible in this code: `bytes.hex()` gives lowercase hex, `str(int)` gives canonical decimal, and the `":".join` of a list whose last item is empty leaves the trailing colon of an empty state.

A language with a signed 32-bit shift needs an unsigned shift for the words. In JavaScript that is `>>>` and not `>>`.

`segment_message` returns the 32 bytes that the mint signs for one sealed segment. A BIP-340 signature over them needs a secp256k1 library, which this script does not use, so this script stops at `M`. The signature vectors above come from the reference implementation of [BIP-340], and any BIP-340 implementation reproduces them from the `seckey` and the `aux` of that section.

[NUT-00]: ../00.md
[NUT-06]: ../06.md
[BIP-340]: https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki
[NUT-13]: ../13.md
