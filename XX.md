# NUT-XX: Compact state filters

`optional`

`depends on: NUT-07`

`uses: NUT-00, NUT-02, NUT-03, NUT-04, NUT-05, NUT-06, NUT-09, NUT-13, NUT-17`

---

This NUT defines compact filters over the state changes of the mint. The mint publishes one filter for each block of a sequence, and each wallet does the match locally, as [BIP-157][bip157] and [BIP-158][bip158] do for Bitcoin. [BIP-158][bip158] uses a Golomb-coded set, which is smaller and which takes its size at build time from a complete set. A block here accepts insertions while it is open, so this NUT uses a Bloom filter at a fixed width.

Today a wallet must name its ecash to follow it: both `POST /v1/checkstate` ([NUT-07][07]) and a [NUT-17][17] subscription carry the exact identifiers that the wallet asks about. A filter carries no identifier. A wallet learns that one of its proofs probably became `SPENT`, or that one of its quotes probably changed, and it does not tell the mint which one. The same filters let a wallet complete a seed restore and disclose little of what it recovers.

[NUT-17][17] calls the identifiers of a subscription `filters`, and it calls a subscription class a `kind`. Here a filter is a bitmap that the mint publishes, and a `kind` is a class of object. Each kind has its own sequence of blocks, and a wallet gets only the kinds that it follows.

The terms of this NUT:

| Term       | Meaning                                                                  |
| ---------- | ------------------------------------------------------------------------ |
| element    | the 32-byte hash of a kind, an object identifier and a state             |
| block      | one Bloom bitmap over the elements of one kind                           |
| open block | the last block of a sequence, which still takes insertions               |
| height     | the index of a block in its sequence, from `0`                           |
| segment    | a run of consecutive blocks of one sequence, served as one file          |
| sequence   | every block of one kind, in order                                        |
| occupancy  | the part of the bits of a bitmap that are set                            |
| baseline   | the last moment at which the mint told the wallet the state of an object |

## Specifications

### Encoding

Every preimage of this NUT is one text string, and each hash is over the UTF-8 bytes of that string. A colon joins the fields:

- `utf8(s)` is the UTF-8 bytes of the string `s`.
- `hex(x)` is the lowercase hex text of the bytes `x`.
- An integer is canonical decimal text. It holds no leading zero, no sign and no separator.
- A point and a digest are `hex`, which is the form that the wire already carries ([NUT-00][00]).
- A field **MUST NOT** hold a colon, so the only colon in a preimage is the one that joins two fields.
- A field can be empty, and the colon before it stays.

A wallet therefore builds a string and hashes it. It decodes no hex, and it packs no integer into bytes.

### Elements

An element is the hash of a kind, an object identifier and a state:

```
E = SHA256(utf8(DOMAIN_SEPARATOR ":" kind ":" id ":" state))
```

Where:

- `DOMAIN_SEPARATOR` is the constant text `Cashu_StateFilter_v1`
- `kind` is one of the strings in the table below
- `id` is the identifier of the object, and depends on `kind`
- `state` is the new state of the object, and depends on `kind`

| `kind`            | `id`                        | `state`                               |
| ----------------- | --------------------------- | ------------------------------------- |
| `proof_state`     | `hex` of the point `Y`      | `"UNSPENT"`, `"PENDING"` or `"SPENT"` |
| `mint_quote`      | the mint quote ID           | the empty string                      |
| `melt_quote`      | the melt quote ID           | `"UNPAID"`, `"PENDING"` or `"PAID"`   |
| `blind_signature` | `hex` of the point `B_`     | the empty string                      |

A wallet takes `Y` as [NUT-07][07] defines it: `hash_to_curve_G1` over the secret bytes on a v3 keyset, which gives 48 bytes, and `hash_to_curve` on a pre-v3 one, which gives 33 ([NUT-00][00]). The element takes the hex of the compressed encoding, with its prefix byte, exactly as [NUT-07][07] carries it, which is 96 characters on a v3 keyset and 66 on a pre-v3 one. `B_` takes the same form.

A kind names the operation, and not the payment method. BOLT11 ([NUT-23][23]), BOLT12 ([NUT-25][25]) and onchain ([NUT-30][30]) share the melt state enum of [NUT-05][05], no mint quote carries a state enum in any method, and a quote ID is unique across the mint ([NUT-04][04]) and not per method. One sequence therefore covers every payment method of its kind. A split by method would show which method a wallet follows, and this NUT does not allow one.

The element includes `state`, so a match names the state that the candidate encodes and the wallet never sends `Y` to learn it. The wallet computes one candidate for each state that it wants, and at most three for one proof. A mint quote carries no state, because the fields that hold its amounts would disclose an amount.

### Insertion events

A mint that advertises a kind **MUST** insert one element for each event in the table below. Apart from the elements that the [Padding](#padding) section allows, it **MUST NOT** insert an element for any other event of that kind.

| `kind`            | Insertion event                                                                                                                                                                                                                |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `proof_state`     | A proof that already exists changes into the state that the element encodes. The mint does not insert the first `UNSPENT` state, because issuance creates it. The mint does insert a change back to `UNSPENT` after `PENDING`. |
| `mint_quote`      | A mint quote changes after the mint creates it. The mint does not insert the creation on its own.                                                                                                                              |
| `melt_quote`      | A melt quote changes into the state that the element encodes, after the mint creates it. The mint does not insert the first state at creation.                                                                                 |
| `blind_signature` | The mint stored the blind signature durably, and `POST /v1/restore` ([NUT-09][09]) can return it.                                                                                                                              |

A proof that the mint spends in one operation takes one insertion, for `SPENT`. Issuance made the `UNSPENT` state of that proof, so no element covers it.

A `mint_quote` element carries the empty string as its state, so the mint inserts the same `E` again at each change of that quote. A wallet that matches one learns only that the quote changed, and it **MUST** then get `GET /v1/mint/quote/{method}/{quote_id}` to learn the current state.

A mint **MUST** commit a state change or a signature durably before it shows the element for that change in any block. After a crash, a published element **MUST NOT** refer to an object that the authoritative endpoint cannot report yet.

A mint **MUST** hash the quote ID in the exact form that it returned to the wallet. An implementation **MUST NOT** change the case of the ID, and **MUST NOT** remove its hyphens. A UUIDv7 holds no colon, so a quote ID of the form below meets the colon rule above. A published filter lets an attacker test a quote ID that the attacker guessed. A mint that publishes filters for a quote kind therefore **MUST** make the quote IDs of that kind as [NUT-04][04] recommends: UUIDv7, with all 74 variable bits from a CSPRNG. The mint **MUST NOT** advertise a quote kind that makes its IDs in another way. A mint whose quote IDs come from another scheme therefore cannot advertise that kind before it changes the scheme, and this NUT gives it no way to cover the quotes of the old scheme.

A `blind_signature` element carries no state, because issuance is one event and not an enum, and no amount, because an amount would disclose a value. Only the wallet that made `B_` can compute a candidate for this kind, because `B_ = Y + rG` needs the blinding factor and the secret.

#### What a match proves

A block records membership, and nothing else. A match says that the mint probably inserted that element into that block. From one match, or from a set of them, a wallet **MUST NOT** derive:

- the order of two state changes;
- the number of times an event happened;
- the current state of an object whose state can return to an earlier value;
- whether the same event happened again inside one block.

A proof that goes `PENDING`, then `UNSPENT`, then `PENDING` again sets the elements of those two states. The two matches give no order, they give no count, and they do not name the state that the proof holds now. The second `PENDING` insertion finds every bit already set, so it changes no byte of the bitmap.

A mint quote that takes two payments inside one block is the same case. Both changes insert the same `E`, because the state field of that kind is empty, and the second insertion changes no byte.

A wallet that matched an object therefore gets the authoritative endpoint for each later change that it must know: `POST /v1/checkstate` ([NUT-07][07]) for a proof, and the quote endpoint for a quote.

A terminal state keeps its value. A mint **MUST NOT** move a proof out of `SPENT`, and it **MUST NOT** move a melt quote out of `PAID`. A `SPENT` match therefore stays true about that proof for the whole life of the proof. It stays probabilistic, and the rules of the match procedure below apply to it.

### Positions

An element sets up to 16 bits in a bitmap of `size` bytes, which is `size * 8` bits. Its positions are the 16 words of two SHA-256 digests:

```
W   = SHA256(utf8(hex(E) ":0")) || SHA256(utf8(hex(E) ":1"))
w_i = the i-th 32-bit big-endian word of W, for i from 0 to 15
p_i = w_i >> (32 - b)
```

Where `0` and `1` are the index of the digest, and `b` is the exponent of the bitmap: `size * 8` is `2^b`. A wallet derives `b` from `size`, and `b` appears in no field that the mint publishes. The size rule below holds `size * 8` between `2^8` and `2^26`, so `b` is between 8 and 26, and the shift of `32 - b` is always defined.

Position `p` is bit `0x80 >> (p & 7)` of byte `p >> 3` of the bitmap. Position `0` is therefore the most significant bit of byte `0`.

The two digests give 512 bits, and the construction cuts them into 16 words, so all 16 positions cost two SHA-256 computations and not 16. This is a slice of one wide digest. It is not the double-hashing construction of [Kirsch and Mitzenmacher][km], which builds position `i` as `h1 + i * h2`. It needs no result beyond the independence of the digest bits.

### Blocks

A block covers one kind. It is a Bloom filter over the elements of that kind: a bitmap of `size` bytes, and all bits are zero when the block opens.

`count` is the number of insertion operations that the mint applied to the block. It is in no hash, the mint publishes it in no field, and the seal rule is its only reader.

A mint **MUST** seal a block when `count` reaches the insertion capacity for its `size`. Nothing else seals a block. A mint **MUST NOT** insert an element into a sealed block.

`size` **MUST** be a power of two from `32` to `8388608` bytes, and the insertion capacity `C(size)` is:

```
C(size) = floor(size * 693147 / 2000000)
```

The integer constant approximates ln(2)/2, which is the number of insertions for each byte at which 16 probes set one half of the bits. A mint **MUST** use the integer formula above, with an intermediate value of at least 64 bits. `C(size)` is the count at which about one half of the bits are set. A bitmap of any other length has no position derivation, so a wallet **MUST** reject a `size` that is not one of the 19 values in the table. The count includes every repeated insertion and every padding element. A block seals at its capacity, and not at a time. A sequence with no insertions does not rotate, and its open block stays open.

| Bitmap `size` |         | Insertion capacity |
| ------------: | ------- | -----------------: |
|            32 |         |                 11 |
|            64 |         |                 22 |
|           128 |         |                 44 |
|           256 |         |                 88 |
|           512 |         |                177 |
|         1,024 | 1 KiB   |                354 |
|         2,048 | 2 KiB   |                709 |
|         4,096 | 4 KiB   |              1,419 |
|         8,192 | 8 KiB   |              2,839 |
|        16,384 | 16 KiB  |              5,678 |
|        32,768 | 32 KiB  |             11,356 |
|        65,536 | 64 KiB  |             22,713 |
|       131,072 | 128 KiB |             45,426 |
|       262,144 | 256 KiB |             90,852 |
|       524,288 | 512 KiB |            181,704 |
|     1,048,576 | 1 MiB   |            363,408 |
|     2,097,152 | 2 MiB   |            726,817 |
|     4,194,304 | 4 MiB   |          1,453,634 |
|     8,388,608 | 8 MiB   |          2,907,269 |

A kind with little traffic therefore keeps its open block for a long time. A wallet that needs a verified negative answer for a height in that block waits for the block to seal, and it uses [NUT-07][07] or the quote endpoint when it cannot wait. A rule that sealed a block on a clock would date that block, so this NUT has no such rule.

A mint chooses `size` from the insertions that it expects for one kind, and not from a clock. It takes the smallest permitted size whose capacity holds the number of insertions that it wants in one block. The capacity divided by the rate of that kind estimates the time from the start of a block to its seal. That estimate is an observation about one mint, and no rule in this NUT reads a clock. No size holds more than `C(8388608)`, so a mint above that rate plans for more than one block. [NUT-XX-SUPPL][suppl] holds the worked rates.

A wallet computes the 16 words one time for each candidate. Two segments of one sequence can take different sizes, so the wallet takes the top `b` bits of each word again for the `size` of each segment that it tests, and not for each block. It stops at the first clear bit, so an absent candidate costs about two byte reads in each bitmap. The chance of a false match follows the occupancy of the bitmap that the wallet holds, which the wallet takes from the popcount of that bitmap, and not from the expectation for `C(size)`. A sealed block sits near one half, where about one test in 65,536 matches a candidate that the block does not hold. A wallet that tests many blocks accumulates that chance, and [NUT-XX-SUPPL][suppl] holds the numbers.

#### Padding

A mint that treats its activity as sensitive **MAY** insert random elements with the real ones, drawn from a uniform distribution over the 32-byte strings. A padding element encodes no event, and it is the one exception to the insertion rule above.

A wallet cannot separate a padding element from a real one, because it tests only the candidates that it computed, and the popcount counts both.

Padding has a cost:

- A padding element uses one unit of capacity, so the block seals earlier.
- An earlier seal gives more blocks for the same number of real events. The sequence therefore costs more bytes to download, and more bytes to store over its life.
- Padding does not keep the activity of the mint confidential. An observer estimates that activity from the rotation rate and from the occupancy of the bitmaps. Padding changes that estimate, and it does not remove it.

#### Interruption and recovery

The whole state of an open block is its `kind`, its `height`, its `size`, its start, its bitmap and its `count`. A mint **MUST** keep that state, or it **MUST** be able to derive it again from its own records. A mint can therefore stop a sequence and continue the same height later.

A mint **MUST** keep enough durable information to find the insertions that it still owes after a crash. How it keeps that information is an implementation choice, and this NUT names none.

A backlog can be larger than the room in the open block. A mint **MUST** then apply the backlog across as many blocks as it needs:

1. Insert into the open block until `count` reaches `C(size)`.
2. Seal that block.
3. Open the next height, and continue there with the rest of the backlog.
4. Repeat until the backlog is empty.

For example, the open block has room for 10 more insertions and the backlog holds 500 elements. The mint applies 10 of them, seals the block, opens the next height, and continues with the other 490.

These rules hold through a recovery:

- A block **MUST NOT** take more than `C(size)` insertions.
- Every element that the mint owes **MUST** reach some block. A sealed block that lost an element is a false negative that no later block corrects.
- A sealed block **MUST NOT** change.
- A mint **MAY** insert an element that it inserted before.
- A duplicate insertion counts toward `C(size)`, in the same way as any other insertion.
- A mint **MUST NOT** present a height as sealed before `count` for that height reaches `C(size)`. [Two seals](#two-seals) gives what a wallet sees of each seal.

A mint that does not know where it stopped therefore replays more of its backlog than it needs. A duplicate sets no new bit, so the bitmap and the digest stay the same. The mint publishes no `count`, so no wallet can name one insertion as a duplicate. The duplicates are still visible in the sequence: each one uses capacity, so the block seals earlier and the sequence holds more blocks for the same events. The lower number of distinct elements also lowers the occupancy at the seal, and that lowers the probability of a false match.

A mint **MUST NOT** change the `size` of an open block, and every block of one segment shares that `size`.

A mint **MAY** serve the open block while it applies a backlog, because an open snapshot is a prefix of the block that seals at that height.

A pause costs freshness, and it does not cost correctness. An element can land in a block that opened after the event, and a wallet that reads forward from its baseline still finds it. A sealed block takes no more elements, so the reverse cannot happen. A wallet **MUST NOT** read the interval of a block as the time of the event: the interval means that the mint applied every element of that block at or before the end of it, and `offsets` gives that interval.

### Sequences

A sequence is the set of blocks for one kind, in order. Each sequence numbers its blocks from `0`, independently of every other sequence.

- A mint **MAY** start a new kind at any time. That sequence starts at height `0`, and the start of its first block is the first moment of the coverage.
- No match can exist before the first start of a sequence, because the mint could insert no element before that moment.
- A mint **MUST NOT** present a sequence as a cover of events that happened before the mint started that sequence.
- A mint **MAY** stop a kind. It **MUST** then remove that kind from its [NUT-06][06] advertisement.
- Sealed segments **MUST** keep the `kind` and the heights of their publication.
- A mint **MUST NOT** restart a kind at height `0` and present it as a continuation of the earlier sequence.

A wallet that still holds blocks of the old sequence can detect a restart: the heights in the index of the mint no longer reach the heights that the wallet holds, and a segment that the wallet kept returns different bytes, which the availability rule below does not allow for a sealed segment. A wallet that kept no block of the old sequence sees a shorter sequence and nothing more. A wallet that detects a restart **MUST** discard every block that it holds for that kind, and read the sequence again from height `0`.

### Segments

A segment is a run of consecutive blocks of one sequence, served as one file. A wallet therefore makes one request for many blocks, and a cold sync of a few thousand blocks takes a few requests.

A wallet learns which kinds exist from the `kinds` array of the [NUT-06][06] setting below. It then asks about one of these kinds:

```http
GET https://mint.host:3338/v1/filters/info/{kind}
```

A wallet can limit the response to the segments that it does not hold:

```http
GET https://mint.host:3338/v1/filters/info/{kind}?from_segment=<int>
```

The mint responds with a `GetFiltersInfoResponse`:

```json
{
  "kind": <str>,
  "open_interval": <int|null>,
  "segments": <Array[SegmentEntry]>
}
```

Where a `SegmentEntry` is:

```json
{
  "size": <int>,
  "url": <str>,
  "offsets": <Array[int]>,
  "digest": <hex_str>,
  "signature": <hex_str>
}
```

Where:

- `kind` is the kind that the wallet asked about.
- `open_interval` is the number of seconds between two refreshes of the newest body. A mint **SHOULD** refresh that body no more often than this value, and a wallet **SHOULD NOT** poll faster. It is `null` when the mint does not publish an open block.
- `size` is the byte length of one block of the segment. The byte offset of block `i` in the body is `i * size`.
- `url` is where the body of the segment is.
- `offsets` holds the Unix timestamp at which each block of the segment opened, in order. Its length is the number of blocks in the segment.
- `digest` is the SHA-256 of the whole body, in hex.
- `signature` is the signature of the mint over the segment, in hex.

Segments are numbered from `0` in each sequence, and the position of an entry in `segments` plus `from_segment` is the index of that segment. A block keeps its height, which is the number of blocks in every earlier segment plus its own index inside its segment.

The rules:

- `segments` **MUST** hold one entry for each segment that the mint serves, in segment order. It is empty only when the mint serves no block of that kind yet.
- `size` **MUST** be one of the 19 values of the capacity table, and every block of the segment takes that length.
- `offsets` **MUST** hold at least one timestamp, and each one **MUST** be equal to or greater than the one before it. The last timestamp of a segment **MUST** be equal to or less than the first timestamp of the next segment.
- An entry **MUST** hold `digest` and `signature` when its segment sealed, and it **MUST NOT** hold either field before that.
- The newest segment is never sealed, so its entry carries neither field. This holds when the mint withholds the open block too, because that block joins its segment at the seal.
- A mint **MUST** return `40001` for a `from_segment` above the index of the newest segment that it serves. A mint that serves no segment answers a `from_segment` of `0` with an empty array.
- A mint that answers a `from_segment` **MUST** start the response at that segment, and it **MUST NOT** cut one, because a wallet checks one `digest` over a whole body.

A mint **MUST NOT** change the `size` or any published timestamp of `offsets` for a segment that it published. `offsets` grows while the segment is the newest one, and a mint **MUST NOT** shorten it, and **MUST NOT** extend it after the segment seals.

`offsets` and the body always agree in length, so a mint publishes only the blocks that it serves. A mint that does not publish an open block therefore lists the newest segment with its sealed blocks only, and the open block appears in `offsets` when it seals. A mint that publishes no open block and whose newest segment holds no sealed block yet leaves that entry out, so `segments` is empty while the first block of the first segment fills. A mint that advertises a kind **MUST** still answer `GET /v1/filters/info/{kind}` in that case, with `open_interval` of `null` and an empty array.

A mint chooses how many blocks a segment holds, and two segments of one sequence need not hold the same number. A segment seals when the open block inside it seals and the segment holds that number of blocks. The mint then opens the next segment. The seal of a block follows the capacity rule above, and the seal of a segment follows the choice of the mint, so a larger segment makes fewer requests and an older newest signature.

`from_segment` discloses the index of the last segment that the wallet holds. That index is a weak signal about the time of its last sync, because the rate at which segments seal follows the traffic of the mint and the size that the mint chose. It discloses nothing about the objects that the wallet follows, and it says nothing about where inside that segment the wallet stopped.

#### Two seals

A block seals and a segment seals. The two events are not the same, and a wallet sees them in different places:

- A block seals when its `count` reaches `C(size)`. Nothing else seals it. The mint publishes no `count`, so a wallet sees that seal only when the next block appears in `offsets`.
- A segment seals when its last block seals and the segment holds the number of blocks that the mint chose for it. A wallet sees that seal when the entry of the segment gains a `digest` and a `signature`.
- A segment therefore cannot seal while its last block is open, and a mint **MUST NOT** publish a `digest` or a `signature` for such a segment.

A bitmap does not show whether its block sealed. The index is the one source for that, so a wallet **MUST** read the sealed state of a block from the index.

#### Segment bodies

A mint **MUST** serve every body on its own host at this route, by the index of the segment:

```http
GET https://mint.host:3338/v1/filters/{kind}/{index}.bin
```

The mint responds with `application/octet-stream`. The body is the bitmaps of the segment, in order, and nothing more. The bitmap of block `i` starts at byte `i * size` and runs for `size` bytes, so `size` is the stride of the body as well as the length of a bitmap.

- The body length **MUST** be `size` multiplied by the length of `offsets`. A wallet **MUST** reject a body of any other length, and treat that segment as one that it does not hold.
- A wallet **MUST** reject a body whose SHA-256 is not the `digest` of that entry, and treat that segment as one that it does not hold.
- A wallet **MUST** hold the whole body of a sealed segment before it reads the absence of a match in any block of that segment, because the `digest` covers the body and not a part of it. A wallet **MAY** range a sealed body to size a download or to show its progress, and it **MUST** then treat those bytes as unverified until it holds the whole body.

The index gives the length of every body, so a client learns the cost of a segment before it asks for the bytes and it needs no `HEAD` request.

`size` is also the span of a range: block `i` is bytes `i * size` through `i * size + size - 1`. Mints **SHOULD** accept a byte range on that route, answer `206 Partial Content` for a range that they satisfy, and advertise `Accept-Ranges: bytes`, as [RFC 9110][rfc9110] defines. A mint **MAY** answer any range with `200` and the whole body, and a wallet **MUST** accept that answer, because a mint behind a cache or a content delivery network does not always control it.

`url` **MAY** be absolute, and a mint that serves its bodies from a content delivery network names that host there. A relative `url` resolves against the host that served the index. The `digest` covers the bytes in both cases, so an absolute `url` costs no integrity. It costs the transport advice below, because the mint then chooses the host that sees the request of the wallet. A wallet that treats the link between its requests as sensitive uses the route above, which is on the host that the wallet chose.

#### The signature of a segment

A sealed segment never changes, so the mint signs it one time, and a wallet can take the index and the bodies from any host.

A mint that supports this NUT **MUST** publish `pubkey` in [NUT-06][06]. The scheme is BIP-340 over secp256k1, as the signing rule of [NUT-00][00] uses. A wallet verifies against the 32-byte x-only form of `pubkey`, which is that 33-byte compressed point without its prefix byte. The mint signs:

```
M = SHA256(utf8(DOMAIN_SEPARATOR_SEGMENT ":" kind ":" index ":" size ":" times ":" hex(digest)))
```

Where:

- `DOMAIN_SEPARATOR_SEGMENT` is the constant text `Cashu_StateFilter_Segment_v1`
- `index` is the index of the segment in its sequence
- `times` is every timestamp of `offsets`, in order, as decimal text, with a comma between two of them and no space
- `digest` is the SHA-256 of the body of the segment

The message carries the label of the segment, and not the bytes alone. Over `digest` alone, a mirror could answer one segment with the body of another, and the wallet would test its candidates against blocks that the body does not hold. `size` is in `M` for the same reason: with the number of timestamps it says where each bitmap of the body starts and ends, and a wrong value makes a wallet read the wrong bits. `times` binds the times, so a mirror cannot serve the right bytes against wrong timestamps and make a wallet date every match in that segment wrongly. The length of `offsets` needs no field of its own, because `times` holds one timestamp for each block.

The rules for a wallet:

- A wallet **MUST** check the signature of a segment before it reads the absence of a match in any block of that segment.
- A wallet that rejects a segment holds no block of it.

The index needs no signature of its own: the one value that a wallet takes from the mint is `pubkey`, from `GET /v1/info` ([NUT-06][06]). That `pubkey` carries the authenticity of the rest of the info of the mint, and this NUT does not improve on it.

#### Authenticity and freshness

A signature authenticates one sealed segment, and it says nothing about the index that carried it. A host that holds a set of signed segments can:

- answer with an older index;
- leave out the recent segments;
- withhold the newest body, or an update to it.

Each of those answers passes every check above, because each segment in it is a segment that the mint signed.

From signed segments alone a wallet establishes two things: the bytes of each segment that it holds, and the absence of a match inside the blocks of those segments. It establishes neither that it holds every segment of the sequence, nor that no newer block exists. No signature covers the newest segment, so a wallet that needs a verified answer for a height inside it waits for that segment to seal. A wallet that needs the tip of a sequence gets the index from the mint itself. Before an action that it cannot reverse it uses [NUT-07][07] or the quote endpoint in any case, and that answer comes from the mint and carries its own freshness.

> [!IMPORTANT]
>
> No filter answers a question that a wallet must answer before an action that it cannot reverse. A wallet **MUST** use [NUT-07][07] or the quote endpoint for each such action.

#### The newest segment

The newest segment holds the open block as its last bitmap, and every earlier bitmap of it is sealed. Its body grows in place: when the open block seals, `offsets` takes one more timestamp and the body takes one more bitmap. The bytes before the last bitmap do not change.

When the segment itself seals, nothing moves. Its entry gains a `digest` and a `signature`, the body at that index is final, and the mint opens the next segment at the next index. A wallet that read the body while it was filling therefore checks it against the `digest` that the index then carries, and it needs no second copy under another name.

Nothing signs the newest segment, so a range costs no verification there. A wallet that holds the first `k` bitmaps asks for bytes from `k * size` onward, and it gets the open block and every block that sealed since its last read. A bitmap does not change once it seals, so that prefix stays good and only the tail moves. A wallet that polls the whole body instead reads every earlier bitmap again at each poll, which grows with the square of the length of the segment.

A wallet that stored a negative answer from the open block, and then moved past that height, never sees the elements that arrive later. An entry with a `digest` holds sealed blocks only, and [Two seals](#two-seals) gives where a wallet reads the sealed state of a block.

A stale index is wrong in one direction only. A sealed segment stays sealed, and the newest segment can seal after the wallet reads the index. A wallet that trusts a stale index can waste one request, and it cannot read a filling body as a sealed one. Wallets **MUST NOT** read protocol state from cache headers, and mints **MUST NOT** use cache headers to carry it. The caching rules use [RFC 9110][rfc9110] and [RFC 9111][rfc9111]:

- A mint **MUST NOT** serve the newest body with `immutable`, and **SHOULD** serve it with `max-age` equal to `open_interval`.
- A mint **SHOULD** put an `ETag` on the newest body, and that `ETag` **MUST** change at every change of the body.
- A body whose segment is no longer the newest never changes again, and a mint **SHOULD** serve it with a long-lived immutable cache policy.
- Wallets **SHOULD** revalidate the newest body with `If-None-Match`, and mints **MAY** answer `304 Not Modified`.
- A wallet that holds the first `k` bitmaps and wants the tail asks for `bytes=<k * size>-` with no conditional header. A wallet **MUST NOT** send `If-Range` for that read. The `ETag` changes at each append, so the condition fails at the one moment that the tail is new, and the mint answers with the whole body. The prefix needs no condition: a sealed bitmap never changes, and the `digest` of the entry covers the body when the segment seals.
- A wallet **MUST NOT** treat a cached copy of a filling body as a sealed one. It **MUST** get that body again after its segment seals, and check the `digest` and the `signature` that the index then carries. It reads a clear bit in the open block as absence at that moment only.

Mints **SHOULD** refresh the newest body at a fixed interval and not serve the bitmap as it changes, so that the response discloses the arrival time of an element to one `open_interval` and not to the poll rate of the client. A mint that refreshes faster than it advertises discloses that arrival time more exactly, and no wallet gains from a faster poll.

#### Availability

Every height below the open block is sealed. Mints **MUST** return `40001` in each of these cases:

- The mint does not cover the kind.
- The index is above the index of the newest segment that the index lists.

A mint **MUST** keep every segment that it sealed, and it **MUST** return the same bytes for a sealed segment at every request. The newest body is the one exception, because it grows until its segment seals. The rule for sealed segments lets a wallet read the whole history after a seed restore. The storage of a sequence therefore grows for its whole life, at about 2.89 bytes for each insertion.

A sealed body is a static file, so a cache, a mirror or a content delivery network serves a range on it with no work from the mint. A mint **MAY** serve sealed segments and the index of a sequence from a cache, a mirror or a content delivery network. A wallet that holds the entry of a segment detects a mirror that answers it with another body. A wallet without the entry of a segment **MUST NOT** use the body. Wallets and mirrors **MAY** keep sealed segments for any time, and serve them from any host.

Wallets **SHOULD** get segments over a transport that does not link them to their mint and melt requests. The onion address of the mint is one such transport, when `urls` lists one ([NUT-06][06]).

A range discloses which blocks a wallet wants. A wallet that asks for one block of a sealed segment shows the host the interval that it cares about, and a wallet that asks for a whole body shows nothing inside it. A range on the newest body discloses only how far behind the wallet is, which `from_segment` discloses in any case. A wallet that treats the interval of its interest as sensitive asks for whole bodies.

A bitmap at an occupancy near one half is almost incompressible, so gzip saves few bytes on a segment body. Mints and wallets **SHOULD** support gzip for `/v1/filters/info/{kind}`, because the timestamps increase in order and such a series compresses well.

### The match procedure

A wallet tests a candidate against the sequence for its kind only.

A wallet needs every block from its baseline for that object to the tip, so it gets the segments that hold those blocks. The baseline is the last moment at which the mint told the wallet the state of that object:

- the response of a swap or a mint operation that the mint completed onto secrets of this wallet. A wallet that stopped before that response holds no baseline from it, and it takes one from [NUT-07][07] instead;
- an answer from `POST /v1/checkstate` ([NUT-07][07]), or from the quote endpoint, for that object.

The moment at which a wallet got a token is not a baseline. Every past holder of those proofs knows their secrets, and such a holder can spend a proof before it transfers the token. The `SPENT` element of that proof can therefore sit in a block that is older than the transfer. A wallet that swaps the proofs of a new token for its own secrets gets a baseline at the moment of that swap, and that swap is the common practice. A wallet that keeps the proofs as it got them has a baseline only from a [NUT-07][07] answer.

A wallet with no baseline for an object reads from the first block of the sequence. The interval before that block stays uncovered, and [NUT-07][07] is the only cover for it.

`offsets` dates a match. A match in block `i` of a segment means that the mint applied that element at or before the end of that block, which is `offsets[i + 1]` inside the segment, and the first timestamp of the next segment for the last block of one. The rule above still holds: the interval is not the time of the event, and a wallet reads it as the bound that the mint published.

Wallets **MUST NOT** treat a filter as authoritative:

- A match **MAY** be a false positive. The chance follows the occupancy of that block, and it is about one in 65,536 for a sealed block.
- The absence of a match does not prove that no state change happened. A mint can delay a block or hold it back. Only the absence of a match in a sealed block covers the whole interval of that block.
- The absence of a match in the open block holds at the moment of the read only. That block takes more elements after the read, so a wallet **MUST** test that height again after the block seals. [The newest segment](#the-newest-segment) gives the rule.
- Nothing in this NUT proves that the mint inserted every element. The blocks of a mint that inserts no element look normal.

A wallet **MUST** confirm the state through [NUT-07][07], or through the quote endpoint for that object, before each action that it cannot reverse. Two such actions are the deletion of a proof from its database and the release of goods.

The sequences that a wallet gets show which kinds it follows: a wallet that gets `blind_signature` only does a restore, and a wallet that gets `mint_quote` only waits for a payment. Wallets that treat this as sensitive **SHOULD** get every advertised sequence when the bandwidth is enough. [NUT-XX-SUPPL][suppl] holds the rest of the disclosure analysis.

### Wallet recovery

A seed restore ([NUT-13][13]) discloses more than any other wallet operation. The candidates that the mint did not sign show how far the counter of the wallet ran, and the final `checkstate` discloses the `Y` of proofs that the mint never saw. A mint that covers both `proof_state` and `blind_signature` removes both facts, because [NUT-13][13] derives the `secret` and the blinding factor `r` from the same seed: a wallet recomputes both halves of an output, so the `B_` that it builds is the `B_` that the mint signed.

#### When the scan applies

A sequence covers no moment before its first block. A sequence can cover less than the full history of a wallet, for three reasons:

- the mint started to publish `blind_signature` filters after it issued that signature;
- the mint stopped the kind and started it again;
- a host left a height out of the index.

A wallet that reads such a sequence as a complete record misses the signatures that no block holds. It then ends the restore with less ecash than the mint can return.

A wallet **MAY** use the scan below only when all of these hold:

- the mint advertises `blind_signature` in `kinds`;
- the first timestamp of `offsets` in the first segment is at or before the birth time of the seed;
- the wallet holds every segment of that sequence from that first block to the tip, and the `digest` and the `signature` of each sealed segment verify.

The birth time of a seed is the earliest moment that the wallet itself recorded for that seed. A wallet that creates a seed records that moment. A wallet that imports a seed has a birth time only when the import carries one, and this NUT defines no transport for it.

A wallet that cannot establish all three **MUST** do the restore as [NUT-13][13] describes. Each of these takes the scan away: a rejected segment, a gap in the index, a sequence that starts after the seed, and a seed with no recorded birth time.

Coverage of one kind says nothing about coverage of another. A wallet **MUST** read the two indexes on their own, and it **MUST NOT** read coverage of `proof_state` as coverage of `blind_signature`, or the reverse. A mint that covers `blind_signature` and not `proof_state` supports the scan, and the wallet then does step 7 through [NUT-07][07]. A mint that covers `proof_state` and not `blind_signature` supports no scan.

The tip of a sequence is not the present. A signature that the mint issued after the snapshot that the wallet read is in no block that the wallet holds, and the scan cannot find it. Step 8 covers that tail.

#### The scan

1. Get every keyset that the mint ever used with `GET /v1/keysets` ([NUT-02][02]). A restore runs for each keyset, because [NUT-13][13] keeps one counter for each keyset, and an inactive keyset can hold recoverable ecash.
2. Read the `blind_signature` and `proof_state` indexes from `/v1/filters/info/{kind}`, and check the conditions above. The quote sequences have no part in a restore.
3. Get the segments that hold the covered range. A wallet that already follows the filters holds them.
4. For each keyset, and for each counter below the limit of the wallet, derive `secret` and `r` as [NUT-13][13] prescribes. Compute `B_` and test its `blind_signature` element. This work is local and needs no request.
5. Send the matches to `POST /v1/restore` ([NUT-09][09]), in batches of `max_array_length` ([NUT-06][06]) or fewer.
6. Unblind each `BlindSignature` in the response with the `r` from step 4, and assemble the proofs.
7. Test the `SPENT` element of each recovered proof against the `proof_state` sequence, from the first block of that sequence. Where that sequence does not cover the proof, use [NUT-07][07] instead. A match marks a proof that another party probably spent.
8. Continue with the batch loop of [NUT-13][13] from the highest counter that step 5 recovered. That loop covers the signatures that the mint issued after the snapshot of step 3.

Step 8 is the batch loop of [NUT-13][13]: the wallet restores in batches, it increments the counter for each batch, and it stops after three empty batches in a row. The scan replaces that loop for the covered range only, and the loop still runs for the tail.

No wallet can remove step 5, because only the mint holds the private key. The wallet sends the amount as zero, because it does not know the amount until the mint answers. A mint answers only for a `BlindedMessage` that it signed before ([NUT-09][09]), and a mint **MUST NOT** answer a restore with a signature that it never issued.

#### The counter after a restore

A wallet **MUST** take the counter of a keyset from the signatures that the mint returned, and never from a match:

- Let `c` be the highest counter for which `POST /v1/restore` returned a valid blind signature for this keyset, over step 5 and step 8 together. The wallet **MUST** set the counter of that keyset to `c + 1`.
- A match in a filter **MUST NOT** advance the counter. A match is probabilistic, and only the mint can say that it signed an output.
- When no request returned a signature for this keyset, the wallet **MUST** leave the counter where it is. A wallet **MUST NOT** move a counter that it already holds to a lower value.

A counter that is too low makes the mint refuse the next outputs of the wallet, because it signed them before. A counter that is too high leaves a gap in the derivation, and a later restore crosses that gap only because [NUT-13][13] continues past three empty batches.

Wallets **MUST NOT** discard a recovered proof after a match of its `SPENT` element. A match is probabilistic, and a deletion is final. Step 7 ranks the proofs and removes none, so step 5 sends every issuance match and not the unspent ones only.

The limit of step 4 is the choice of the wallet, and an extension of the range costs no request. Each false match there puts a `B_` that the mint never signed into the restore request, which is the one disclosure that this method does not remove. [NUT-13][13] discloses three hundred unused candidates for each keyset in every case, so a wallet can scan far past that count before it discloses as much. Wallets **SHOULD** set the limit against that number, and not against their derivation speed.

A wallet that recovers one interrupted operation does none of this. It already holds the exact blinded messages that it sent, which is the [NUT-03][03] case of [NUT-09][09]. It sends those, and the filters have no part in it.

[NUT-XX-SUPPL][suppl] holds the limit of the scan and the arithmetic that sets it.

> [!NOTE]
>
> `B_` points to the wallet that made it more strongly than `Y` points to the wallet that holds the proof. Only a party that knows the blinding factor can compute `B_ = Y + rG` again, and every past holder of the proof knows `Y`. A `B_` that the mint did not sign therefore tells the mint that the sender made that output.

## Test vectors

The [test vectors][tests] cover the construction of an element, the derivation of a position, the layout of a bitmap, the capacity of each `size` and the message that a mint signs for a segment. They stop at that message, because a BIP-340 signature needs a library that the reference script does not use. The vectors are normative. An implementation that does not reproduce them does not interoperate. A reference script in the same file produces every value there.

## Example

A wallet reads the index of a sequence:

```bash
curl -X GET https://mint.host:3338/v1/filters/info/proof_state
```

```json
{
  "kind": "proof_state",
  "open_interval": 60,
  "segments": [
    {
      "size": 32768,
      "url": "/v1/filters/proof_state/0.bin",
      "offsets": [1797000000, 1797000195, 1797000390],
      "digest": "3a3ed164...",
      "signature": "b17e..."
    },
    {
      "size": 32768,
      "url": "/v1/filters/proof_state/1.bin",
      "offsets": [1797000585, 1797000780, 1797000975],
      "digest": "c8f2a591...",
      "signature": "e13d..."
    },
    {
      "size": 32768,
      "url": "/v1/filters/proof_state/2.bin",
      "offsets": [1797001170]
    }
  ]
}
```

Each block takes 32,768 bytes, which is 262,144 bits, so `C(32768)` is 11,356 insertions and a block seals at that count. Segment `0` holds three blocks, so its body is 98,304 bytes and the bitmap of its third block starts at byte 65,536. The sequence holds seven blocks, at heights 0 to 6: segment `0` holds heights 0 to 2, segment `1` holds heights 3 to 5, and segment `2` holds height 6. Segment `2` is the last entry and carries no `digest`, so height 6 is the open block.

A match in the second block of segment `1` is a match at height 4. It dates to the interval 1797000780 to 1797000975, and the wallet reads that as the bound by which the mint applied the element.

A wallet that already holds the two sealed segments asks for the rest:

```bash
curl -X GET "https://mint.host:3338/v1/filters/info/proof_state?from_segment=2"
```

A wallet gets a body from the route on the host of the mint, or from the `url` of the entry:

```bash
curl -X GET https://mint.host:3338/v1/filters/proof_state/1.bin
```

The response is 98,304 bytes of `application/octet-stream`. The SHA-256 of the whole body is the `digest` of that entry, and the wallet checks it before it reads any bit.

Segment `2` holds one block so far, so its body is 32,768 bytes and it grows by 32,768 bytes at each seal. When that segment seals, its entry gains a `digest` and a `signature`, the body at `/v1/filters/proof_state/2.bin` is final, and the mint opens segment `3`. The bytes never move between URLs.

One proof goes through the whole procedure. Its baseline is the response of the swap that made it, at 1797000600, which falls inside height 3. The wallet therefore needs heights 3 to 6:

1. It gets segment `1`, and it checks the `digest` and the `signature` of that entry before it reads a bit of the body.
2. It computes the three candidates of that proof, one for each state of the kind. It derives the 16 words of each candidate one time, and it takes the top 18 bits of each word, because 32,768 bytes hold 2^18 bits.
3. It tests the three candidates against the blocks at heights 3, 4 and 5, and each test stops at the first clear bit.
4. The `SPENT` candidate matches at height 4. The wallet reads that as a probable spend at or before 1797000975, with about one chance in 65,536 that the block holds no such element.
5. It sends `POST /v1/checkstate` ([NUT-07][07]) for that proof, and it acts on that answer and never on the match.
6. It tests height 6 in the body of segment `2` as well. A clear bit there holds for that read only, so the wallet tests height 6 again after that block seals.

## Error codes

See [Error Codes][errors]:

- `40001`: Unknown filter kind or segment

One code covers both cases, because a wallet answers both in the same way: it reads the `kinds` array of [NUT-06][06] again, and it reads `GET /v1/filters/info/{kind}` again.

## Mint info setting

A mint signals support for compact state filters in [NUT-06][06], with this setting:

```json
"nuts": {
    "XX": {
      "supported": true,
      "kinds": ["proof_state", "mint_quote", "melt_quote", "blind_signature"]
    }
}
```

A mint that sets `supported` to `true` **MUST** also publish `pubkey` in [NUT-06][06], because a wallet needs it to check the signature of a segment.

`kinds` is the array of the `kind` values that the filters of the mint cover, with one sequence for each value. A mint that advertises a kind covers that kind for every payment method that it supports, and this setting cannot express partial coverage. A mint that stops a kind **MUST** remove it from this array. A wallet discovers which kinds exist from this array only, and `GET /v1/filters/info/{kind}` is the one source for the parameters and the heights of each sequence.

[00]: 00.md
[02]: 02.md
[03]: 03.md
[04]: 04.md
[05]: 05.md
[06]: 06.md
[07]: 07.md
[09]: 09.md
[13]: 13.md
[17]: 17.md
[23]: 23.md
[25]: 25.md
[30]: 30.md
[errors]: error_codes.md
[tests]: tests/XX-tests.md
[suppl]: suppl/XX.md
[bip157]: https://github.com/bitcoin/bips/blob/master/bip-0157.mediawiki
[bip158]: https://github.com/bitcoin/bips/blob/master/bip-0158.mediawiki
[km]: https://www.eecs.harvard.edu/~michaelm/postscripts/tr-02-05.pdf
[rfc9110]: https://www.rfc-editor.org/rfc/rfc9110
[rfc9111]: https://www.rfc-editor.org/rfc/rfc9111
