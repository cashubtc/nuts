# NUT-XX-SUPPL: Compact state filters

`for: NUT-XX`

---

This file holds the disclosure analysis and the arithmetic behind the numbers that [NUT-XX][XX] cites. Nothing here is normative.

## What a wallet discloses

Each false positive adds one [NUT-07][07] request, and that request discloses the `Y` of the candidate. The number of these requests is the number of candidates, multiplied by the number of blocks that the wallet tests, multiplied by the probability. The number of blocks follows the rotation, and not the volume of the mint. The mint sizes each sequence for that rotation on its own, so a split by kind does not change the number of requests.

At a rotation of one block a day, a wallet that follows 50 proofs across two states expects about 0.56 false positives in one year. A cold restore of 10,000 proofs over one year of blocks expects about 111. A mint that wants fewer of these requests uses a larger size. A larger size reduces the number of blocks, and it does not change the bytes for each insertion. The result is a slower rotation and an older view.

A wallet that gets every advertised sequence discloses the same amount as a wallet that reads one combined sequence. A wallet that gets a subset accepts the disclosure of which kinds it follows.

`from_segment` goes to the host that serves the index, and that host is not always the mint. A wallet that gets the index and the bodies from a mirror sends nothing at all to the mint.

One disclosure stays. The filters remove the candidates that the mint never signed, and they remove the `Y` of every recovered proof. They do not remove the link inside one restore request. Every `B_` in it belongs to one wallet, and the mint learns which of its past signatures that wallet holds. That is the price of [NUT-09][09], and [NUT-XX][XX] does not change it.

A sealed block discloses only that its insertions happened inside its interval. An open block discloses more, because a client that polls it sees each insertion inside one refresh interval. Every past holder of a proof knows its `Y`, and each one can watch for the redemption of that proof. From sealed blocks they learn the rotation of the redemption, and from an open block they learn the refresh interval of it. A mint that does not accept this result serves no open block.

## The limit of the restore scan

[NUT-13][13] stops after three hundred counters, because each extension of the range adds one round trip. In the filter scan an extension adds no request, and the work for each candidate is the derivation that the wallet does anyway.

A candidate matches falsely at the same probability as any other test. Each false match puts a `B_` that the mint never signed into the restore request, which is the disclosure that the method removes everywhere else. [NUT-13][13] discloses three hundred unused candidates for each keyset in every case, so a wallet can scan about fifty thousand counters for each keyset before it discloses as much, and it discloses no `Y` at any range.

The same probability gives the cost of a deletion. An unspent proof matches somewhere in one year of blocks about one time in one hundred and eighty. A wallet that holds five hundred unspent proofs therefore destroys about three of them at every restore, which is why a `SPENT` match ranks a proof and never removes it.

The backfill at migration discloses about how many records the mint holds, because the number of blocks that it fills follows that count. A mint that treats its history as sensitive pads the backfill with random elements, at the cost of a shorter first rotation.

## Design notes

The colon between the fields of an element makes them unambiguous, because no field holds a colon and the kinds and the states come from closed sets. It separates a v3 element from a pre-v3 one too, because hex carries the width of a point in its character count: 66 characters for 33 bytes, and 96 for 48. A later NUT can add a kind, and that kind needs no registry of tags. Such a kind must hold no colon, and it must not read as a colon joined pair of the fields that exist.

A split by payment method would divide the anonymity set across smaller sequences, on top of showing which method a wallet follows. A split by kind is different: it lets the mint size each kind to the rate of that kind.

The `blind_signature` kind makes a mint insert about twice as many elements, because a swap makes about as many outputs as it uses inputs. That kind has its own sequence, so it changes neither the rotation nor the block size of any other kind.

A block at its capacity uses about 2.89 bytes for each insertion at every size, so the total bitmap bytes for a set of insertions are about the same at any split. The split helps the wallet, because the wallet gets only the kinds that it follows. The split also adds per-sequence metadata, and one response and one newest body for each kind.

[XX]: ../XX.md
[07]: ../07.md
[09]: ../09.md
[13]: ../13.md
