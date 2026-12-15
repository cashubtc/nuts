# NUT-CTF-split-merge: Conditional Token Convert (Split, Merge, Recombine)

`optional`

`depends on: NUT-CTF`

Reference implementation: the `ctf-and-atomic-exchange` branch of a [cdk fork](https://github.com/joemphilips/cdk/tree/ctf-and-atomic-exchange). That branch implements several proposals together: NUT-CTF, NUT-CTF-split-merge, NUT-CTF-numeric, NUT-Exchange, NUT-Exchange-partial-fill, and NUT-CTF-settle. Read only the parts that this NUT names.

---

This NUT defines a single **convert** operation for conditional tokens ([NUT-CTF][CTF]): any payoff-preserving rebalance of conditional positions. Convert subsumes four operations:

- **Split**: deposit collateral, receive a complete set of conditional tokens.
- **Merge**: surrender a complete set of conditional tokens, recover collateral.
- **Recombine**: regroup outcome collections (e.g. `A` + `B|C` → `A|B|C`) without touching collateral.
- **Conversion** (negative-risk style): cross the collateral boundary mid-bundle (e.g. `A|B|C` + `B|C|D` → collateral + `B|C`).

A convert works within one condition, or over the joint outcomes of several conditions. The second form handles combinatorial positions such as "`PARTY_A` wins **and** `HI`"; see [Nested Collections](#nested-collections) and [Joint Convert](#joint-convert).

Inspired by the [Gnosis Conditional Token Framework](https://conditional-tokens.readthedocs.io/en/latest/) ([contracts](https://github.com/gnosis/conditional-tokens-contracts)), whose `splitPosition`/`mergePositions` operate on arbitrary partitions of any outcome collection. [Polymarket](https://github.com/Polymarket/ctf-exchange-v2)'s negative-risk position conversion is the special case where collateral appears mid-bundle; convert provides it natively with no separate adaptor.

Caution: Applications must verify that the mint supports both NUT-CTF and NUT-CTF-split-merge via the [info][06] endpoint.

## Overview

```
           Register            Convert (split)          Trade                Convert (merge)        Attest          Redeem
Wallet ────────────► Mint   User ──────────────► Conditional ◄───────────►  User ──────────►  ...  Oracle ──────►  Winner ─────►
       cond. info    creates    collateral        Tokens         NUT-03      complete set            Signs          redeem_outcome
                     keysets    + fee F            (per-OC                    → collateral           Outcome        → Regular
                                                   keysets)                   (− fee F)                              Keyset
```

1. **Register**: Condition registered via [NUT-CTF][CTF] with requested outcome collections to create conditional keysets.
2. **Convert**: `Alice` submits an input bundle of proofs and an output bundle of blinded messages; the mint signs the outputs iff the operation is payoff-preserving after a flat fee (see [Conservation Rule](#conservation-rule)).
3. **Trade**: Standard [NUT-03][03] swaps within the same conditional keyset.
4. **Attest**: Oracle signs winning outcome.
5. **Redeem**: Winners use `POST /v1/redeem_outcome` ([NUT-CTF][CTF]).

## Payoff-Vector Model

For a condition with outcome-atom set **Ω**, a token for outcome collection `S` with amount `a` is the **payoff vector** that pays `a` on each outcome in `cover(S)` and `0` elsewhere. **Collateral** — plain ecash on a regular keyset — is the **all-ones** vector: it pays on every outcome in Ω.

A convert is valid iff the input and output payoff vectors are equal after deducting a flat fee on every outcome. This single condition generalises split, merge, recombine, and conversion.

## Convert Operation

```http
POST https://mint.host:3338/v1/ctf/convert
```

**Request** of `Alice`:

```json
{
  "condition_id": <hex_str>,
  "parent_collection_id": <hex_str>,
  "inputs": {
    "<outcome_collection_or_*>": <Array[Proof]>,
    ...
  },
  "outputs": {
    "<outcome_collection_or_*>": <Array[BlindedMessage]>,
    ...
  }
}
```

- `condition_id`: 64-char hex (error 13021 if unknown). A [joint convert](#joint-convert) gives `condition_ids` in its place.
- `parent_collection_id` (optional): reserved. It MUST be omitted or the all-zero 32-byte hex string; any non-zero value MUST be rejected.
- `inputs` / `outputs`: objects mapping each map key to an array of `Proof` / `BlindedMessage`. A map key is either a **canonical outcome collection string** (see [Canonical Collection Encoding](#canonical-collection-encoding)) or the reserved key `"*"` denoting **collateral**:
  - `"*"` uses the **regular keyset** of the collateral unit.
- Duplicate JSON member names within `inputs` or `outputs` MUST be rejected.

**Response** of `Bob`:

```json
{
  "signatures": {
    "<outcome_collection_or_*>": <Array[BlindSignature]>,
    ...
  }
}
```

Each `signatures` array preserves the order of the corresponding `outputs` array.

```bash
curl -X POST https://mint.host:3338/v1/ctf/convert \
  -H "Content-Type: application/json" \
  -d '{"condition_id":"a1b2c3...","inputs":{"*":[...],"A":[...],"B|C":[...]},"outputs":{"A|B|C":[...]}}'
```

### Special Cases

| Operation  | `inputs`                                          | `outputs`                                         |
| ---------- | ------------------------------------------------- | ------------------------------------------------- |
| Split      | `{"*": [...]}`                                    | per-outcome-collection map covering every outcome |
| Merge      | per-outcome-collection map covering every outcome | `{"*": [...]}`                                    |
| Recombine  | conditional collections only (no `"*"`)           | conditional collections only (no `"*"`)           |
| Conversion | conditional ± `"*"`                               | conditional ± `"*"`                               |

## Conservation Rule

Let:

- For each entry, let its **cover** be `Ω` if its keyset is the collateral keyset (the `"*"` entry), otherwise the outcome set of the canonical collection recorded in that keyset's **metadata** (see [Coverage From Keyset Metadata](#coverage-from-keyset-metadata)). The map key is validated to equal that canonical collection but is never itself used to compute coverage.
- `in(o)` = the sum of input amounts whose entry covers `o`, for each `o ∈ Ω`.
- `out(o)` = the sum of output amounts whose entry covers `o`, for each `o ∈ Ω`.
- `F` = `ceil( Σ input_fee_ppk / 1000 )` over **all** input proofs (both `"*"` and conditional), per [NUT-02][02]. This flat fee is denominated in the collateral unit.

`Bob` MUST enforce, for **every** `o ∈ Ω`:

```
out(o) == in(o) − F
```

and MUST reject the request unless `in(o) ≥ F` for every `o ∈ Ω` (error 13041).

`in(o)` and `out(o)` are computed by expanding each token's **registered** canonical collection to its outcome set and summing overlaps **per outcome** (collections on the same side may overlap; e.g. outputs `A|B` and `B|C` both contribute to outcome `B`).

This rule:

- preserves the payoff vector exactly except for the flat fee `F`, which the mint retains on **every** outcome — so the fee is real collateral the mint keeps regardless of which outcome the oracle attests (non-contingent);
- requires the input bundle to cover the fee on every outcome. For a floor-0 recombine the user includes `F` of collateral under `"*"` to satisfy `in(o) ≥ F` everywhere;
- reduces to the classical split (`each outcome collection total == sum(inputs) − F`) and merge.

### Examples

**Split** (binary market, 100 sats collateral, `F = 0`):

- `inputs["*"]`: 100 sats (regular keyset `009a1f293253e41e`)
- `outputs["YES"]`: 100 sats (conditional keyset `00abc123def456`)
- `outputs["NO"]`: 100 sats (conditional keyset `00def789abc012`)
- `in(YES)=in(NO)=100`; `out(YES)=out(NO)=100`. ✓

**Recombine** (`Ω = {A,B,C,D}`, `F = 1`):

- `inputs`: `{"*": 1, "A": 1, "B|C": 1}` → `in = (A:2, B:2, C:2, D:1)`
- `outputs`: `{"A|B|C": 1}` → `out = (A:1, B:1, C:1, D:0)`
- `out(o) == in(o) − 1` for every `o`. ✓ The mint keeps 1 on every outcome.

**Conversion** (negative-risk style, `Ω = {A,B,C,D}`, `F = 1`):

- `inputs`: `{"A|B|C": 100, "B|C|D": 100}` → `in = (A:100, B:200, C:200, D:100)`
- `outputs`: `{"*": 99, "B|C": 100}` → `out = (A:99, B:199, C:199, D:99)`
- `out(o) == in(o) − 1` for every `o`. ✓ The holder withdraws 99 sats of spendable collateral (the bundle's guaranteed floor minus the fee) plus a `B|C` position, with no oracle attestation.

## Coverage From Keyset Metadata

A map key is untrusted text and MUST NOT be used to compute coverage. For every non-`"*"` entry, `Bob` MUST resolve each `Proof`/`BlindedMessage` keyset `id` to its **stored keyset metadata** (error 12001 if unknown) and verify that the metadata matches this `condition_id`, unit, and a canonical outcome collection. In a convert on one condition the keyset MUST be a root keyset: `Bob` rejects a keyset of a [nested collection](#nested-collections) (error 13041), even when one of its components belongs to this condition. The request map key MUST equal that canonical collection (error 13041 otherwise). `cover()` is derived from the metadata, never from the request string. Every `"*"` proof/message MUST use the regular collateral keyset defined above (error 13017 if a regular/conditional keyset is placed under the wrong key).

## Canonical Collection Encoding

Outcome collections have a single canonical string form, used both as map keys here and in [NUT-CTF][CTF] keyset-ID derivation, so that `A|B` and `B|A` denote one keyset:

- Outcome names are NFC-normalised.
- Components are ordered by **condition type**:
  - **enum** ([NUT-CTF][CTF]): by the outcome's index in `announcements[0].oracle_event.event_descriptor.outcomes` — the same announcement that defines `outcome_count` in the [condition ID][CTF]. All announcements for a condition MUST share the same ordered outcome list, so this index is unambiguous.
  - **numeric** ([NUT-CTF-numeric][CTF-numeric]): the fixed synthetic order `["HI", "LO"]`, independent of digit-oracle fields.
- Components are joined by `|`. A literal `|` in an outcome name is escaped `\|`; a literal `\` is escaped `\\`.

`Bob` MUST reject (error 13041): non-canonical ordering or encoding, duplicate outcomes, empty components, unknown outcomes, malformed escapes, the reserved token `"*"`, and any **full-set** cover.

## Mint Behavior

`Bob`:

1. Looks up the condition (error 13021 if not found). Rejects if an attestation has been recorded for the condition (error 13042), or if any involved keyset is inactive (error 12002). These two conditions are the only cutoffs: maturity is **not** a cutoff, and there is no separate status check — a `violation` status implies a recorded (conflicting) attestation, and an `expired` condition implies inactive keysets, so both are already covered. Convert is allowed until an attestation is recorded, provided the keysets are still active.
2. Rejects any non-zero `parent_collection_id`. For each entry, resolves keyset metadata and validates `condition_id`, unit, canonical collection == map key, and `"*"` ↔ collateral keyset placement (see [Coverage From Keyset Metadata](#coverage-from-keyset-metadata)).
3. Rejects if any two input proofs across all entries share a secret (error 11007), or if any input or output amount is not positive, or if there is no input, or if `outputs` is empty.
4. Verifies all input proofs are valid and unspent (errors 10001 / 11001).
5. Computes `in(o)`, `out(o)`, and `F`, and enforces the [Conservation Rule](#conservation-rule) for every `o ∈ Ω` (error 13041).
6. Atomically marks all input proofs spent, signs all output blinded messages, and persists the signatures in a **single transaction**. No output is signed until every input is verified and reserved.

## Nested Collections

A **nested collection** is the conjunction of outcome collections of different conditions, for example "`PARTY_A` wins **and** `HI`". A token of a nested collection pays only when all of them pay.

- A **root collection** is an outcome collection of one condition, as in [NUT-CTF][CTF].
- The **components** of a nested collection are two or more root collections. Each component MUST belong to a different condition, and all the conditions MUST have the same collateral unit (error 13051).
- The **depth** of a collection is the number of its components. A root collection has depth 1. A mint advertises the largest depth that it supports as `max_depth` (see [Mint Info Setting](#mint-info-setting)).

This document writes the nested collection of `S1` and `S2` as `S1∧S2`. The examples use depth 2. The rules are the same at every depth.

### Nested Collection ID

```
nested_collection_id = x_only( lift_x(id_1) + lift_x(id_2) + ... + lift_x(id_k) )
```

- `id_1` … `id_k`: the `outcome_collection_id` values of the components ([NUT-CTF][CTF]).
- `lift_x`: the [BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki) lift to the point with even `y`. The `hash_to_curve` of [NUT-00][00] returns a point with even `y`, so `lift_x` returns the original point.
- `+`: secp256k1 point addition. If the sum is the point at infinity, the collection is invalid (error 13046).

The sum is always over the components. It MUST NOT be computed from the ID of a smaller nested collection: an x-only ID does not keep the sign of its point, so such a result could depend on the order in which the components were added. Computed from the components, the ID does not depend on their order. A nested keyset reports this value as its `outcome_collection_id`.

### Payout of a Nested Token

Let `ratio(C, S)` be the payout ratio of a root collection `S` after the mint records a result for its condition `C`:

- enum condition: `1` if `S` contains the recorded outcome, otherwise `0`;
- numeric condition ([NUT-CTF-numeric][CTF-numeric]): `hi_payout_ratio` for `HI` and `lo_payout_ratio` for `LO`.

A nested token of face `a` is worth `a` multiplied by the ratio of each of its components. For the components `(C1, S1)` and `(C2, S2)` this is `a * ratio(C1, S1) * ratio(C2, S2)` in collateral.

### Nested Keysets

Each nested collection that is in use has one conditional keyset. Order the components so that their condition IDs ascend when compared as byte strings: `(C1, S1)`, `(C2, S2)`, …, `(Ck, Sk)`. The keyset ID extends the [NUT-CTF][CTF] derivation with every component in that order:

```
<NUT-02 V2 base preimage>
  + "|condition_id:" + C1_hex + "|outcome_collection_id:" + id_1_hex
  + "|condition_id:" + C2_hex + "|outcome_collection_id:" + id_2_hex
  ...
  + "|condition_id:" + Ck_hex + "|outcome_collection_id:" + id_k_hex
```

A wallet recomputes this ID to verify every component of a nested keyset.

In `GET /v1/conditional_keysets` ([NUT-CTF][CTF]), the entry of a nested keyset has `outcome_collection_id` set to the `nested_collection_id`. It has a `components` array in place of the fields `condition_id` and `outcome_collection`:

```json
{
  "components": [
    {
      "condition_id": <hex_str>,
      "outcome_collection": <str>,
      "outcome_collection_id": <hex_str>
    },
    ...
  ]
}
```

`components` is in the order above. A root keyset has no `components` field. A keyset with `components` is not a keyset of any single condition: a convert or a settlement on one condition MUST NOT accept it. The condition-scoped filter returns a nested keyset for each of its conditions. The `keysets` map of `ConditionInfo` lists root keysets only.

**Lifetime.** While a nested keyset can be redeemed, `Bob` MUST keep the recorded result of each of its conditions. `Bob` MUST also keep an active keyset for the collection of those components whose conditions have no recorded result, because [redemption](#redemption-of-nested-tokens) signs outputs in it. The [vesting period][CTF] of a nested keyset starts at the latest `event_maturity_epoch` of its conditions. Until it ends, a condition of the keyset that has no recorded result MUST stay open to an attestation, also after the vesting period of its own root keysets.

### Nested Keyset Creation

Nested keysets are created by `POST /v1/conditions` ([NUT-CTF][CTF]) with a `parent_collection_id`. The condition is already registered. The request names the parent collection under which the collections of that condition are nested:

```json
{
  "threshold": <int>,
  "announcements": <Array[hex_str]>,
  "collateral": <str>,
  "parent_collection_id": <hex_str>,
  "outcome_collections": <Array[str]>,
  "fee": <Array[Proof]>,
  "outputs": <Array[BlindedMessage]>
}
```

- `threshold`, `announcements`, `collateral`: The values of the condition's registration. A numeric condition also repeats the fields of [NUT-CTF-numeric][CTF-numeric]. `tags` are ignored.
- `parent_collection_id`: The `outcome_collection_id` of a collection that has a keyset at this mint, as 64 lowercase hexadecimal characters. It is a root collection or a nested collection.
- `outcome_collections` (optional): Canonical collections of the condition. If omitted, every collection of the condition that has a root keyset.
- `fee`, `outputs`: As in a registration.

The response is the registration response. Its `keysets` map gives the nested keyset ID of each requested collection.

`Bob`:

1. Computes `condition_id` as in a registration. The condition MUST be registered (error 13021) with the same parameters (error 13028).
2. Resolves `parent_collection_id` to a collection `P` from its keyset records. `Bob` rejects the request (error 13051) if the ID is malformed or unknown, if `P` has a component of this condition, if its collateral unit differs, or if the depth of `P` plus one exceeds `max_depth`.
3. For each requested collection `S`, the new collection is `P` with the component `(condition_id, S)` added. `Bob` requires a keyset for every collection that is made by removing one component from the new collection (error 12001). At depth 2 these are the two root keysets.
4. Rejects the request if any condition of the new collection has a recorded attestation (error 13042).
5. Creates the keysets that do not exist yet and charges `registration_fee_per_keyset` for each of them. `registration_fee_base` is not charged. Keysets that exist are returned and not charged, so the request is idempotent. The rules of the [NUT-CTF][CTF] registration fee for `fee`, `outputs`, `change` and atomic consumption apply to this amount.

Step 3 has this result: for every nested keyset, each collection that is made of some of its components also has a keyset.

The word "parent" describes this request only. The keyset of `PARTY_A∧HI` is the same keyset whether `PARTY_A` or `HI` was named as the parent. A [joint convert](#joint-convert) has no parent.

### Redemption of Nested Tokens

`POST /v1/redeem_outcome` ([NUT-CTF][CTF]) accepts inputs from one nested keyset. The request has no new field. The keyset of the `outputs` selects the components that the redemption removes:

- All `outputs` MUST use one keyset. It is a keyset of a collection that is made of some of the input's components, or a regular keyset of the collateral unit, which stands for no component (error 13017).
- The redemption **removes** the components of the input that the output collection does not have. It MUST remove at least one component, and the condition of each removed component MUST have a recorded result (error 13014).
- The payout is `floor(sum(inputs) * r)`, where `r` is the product of `ratio(C, S)` over the removed components. `Bob` MUST reject a payout of zero (error 13015).

Every other check of a root redemption applies unchanged: the inputs are valid, unspent and distinct, and `Bob` marks them spent and signs the outputs in one transaction. Fees apply as in a root redemption. The payout uses exact integer arithmetic and rounds once for each request, as in [NUT-CTF-numeric][CTF-numeric].

A wallet normally removes every component that has a recorded result. The payout uses recorded results only, and a recorded result does not change. A result that `Bob` records while the request is in progress therefore cannot change the payout.

At depth 2 the usual requests are:

| Recorded result | `outputs` keyset                             | Payout                                               |
| --------------- | -------------------------------------------- | ---------------------------------------------------- |
| neither         | —                                            | rejected (error 13014)                               |
| one condition   | an active root keyset of the other component | `floor(sum(inputs) * ratio(Cr, Sr))`                 |
| both conditions | a regular keyset of the collateral unit      | `floor(sum(inputs) * ratio(C1, S1) * ratio(C2, S2))` |

`(Cr, Sr)` is the component whose condition has the recorded result. When only one condition has a result, the holder receives ordinary root tokens of the other condition and holds a normal position in it.

**Example.** A holder has 100 `PARTY_A∧LO`. The amounts are before fees.

- `C` settles first with `LO` ratio 0.70: the holder redeems 70 `PARTY_A`. If `PARTY_A` wins later, 70 `PARTY_A` redeem 70 collateral.
- `E` resolves first and `PARTY_A` wins: the holder redeems 100 `LO`, an ordinary position in `C`.
- `E` resolves first and `PARTY_B` wins: the token is worthless.

### NUT-03 Swap

The [NUT-CTF][CTF] rule applies unchanged. A nested keyset's `outcome_collection_id` is its `nested_collection_id`, so a swap stays within one nested collection.

## Joint Convert

A **joint convert** is a convert over the joint outcomes of two or more conditions. It moves value between plain ecash, root tokens and nested tokens in one request.

**Request** of `Alice`:

```json
{
  "condition_ids": <Array[hex_str]>,
  "inputs": {
    "<outcome_collection_id_or_*>": <Array[Proof]>,
    ...
  },
  "outputs": {
    "<outcome_collection_id_or_*>": <Array[BlindedMessage]>,
    ...
  }
}
```

- `condition_ids`: Two or more condition IDs, in ascending order as byte strings, without duplicates (error 13041). Each MUST be a registered condition (error 13021). It takes the place of `condition_id`; a request MUST NOT have both (error 13041). The conditions MUST have the same collateral unit, and their number MUST NOT exceed `max_depth` (error 13051).
- A map key is `"*"` or the `outcome_collection_id` of a collection, as 64 lowercase hexadecimal characters. A collection string is not a key of a joint convert, because it does not name its condition.

The response has the same keys as the request's `outputs`.

### Joint Outcomes

Let `Ω_1`, …, `Ω_k` be the outcome-atom sets of the listed conditions. The outcome set of the request is their product `Ω = Ω_1 × … × Ω_k`. A **joint outcome** is one atom of each listed condition. `Bob` MUST reject a request whose `Ω` is empty (error 13041). `Bob` MAY limit the number of joint outcomes of a request, and rejects a request above its limit (error 13051).

`Bob` derives the cover of each entry from its stored keyset metadata, as in [Coverage From Keyset Metadata](#coverage-from-keyset-metadata):

- `"*"`: The regular keyset of the collateral unit (error 13017). It covers all of `Ω`.
- Any other key: A root keyset or a nested keyset. It covers the joint outcomes in which every component contains the atom of its condition. A listed condition that has no component in the keyset does not restrict the cover.

`Bob` MUST reject a keyset that has a component of a condition that is not listed, and a map key that differs from the `outcome_collection_id` of the keyset (error 13041).

### Joint Rules

The [Conservation Rule](#conservation-rule) applies with `o` ranging over the joint outcomes: `out(o) == in(o) − F` and `in(o) ≥ F` for every `o ∈ Ω`. `F` is computed as in a convert on one condition. The steps of [Mint Behavior](#mint-behavior) apply with these changes:

- **Entries.** The request has no `parent_collection_id`. In place of the checks of `condition_id` and of the collection string in step 2, `Bob` applies the checks of [Joint Outcomes](#joint-outcomes).
- **Fee.** `Bob` retains `F` on every joint outcome, so the inputs MUST cover `F` on every joint outcome. A request whose conditional inputs do not cover all of `Ω` includes `F` of collateral under `"*"`.
- **Cutoff.** `Bob` MUST reject the request if any listed condition has a recorded attestation (error 13042), or if an involved keyset is inactive (error 12002).
- **Keysets.** A nested keyset MUST exist before the request (error 12001); see [Nested Keyset Creation](#nested-keyset-creation).

Conservation on every joint outcome keeps the total entitlement equal, before rounding, for every result of every listed condition. Each redemption rounds down, so separate redemptions can pay less in total. For a numeric condition the atoms are `HI` and `LO`, and the payout of a token is linear in them ([NUT-CTF-numeric][CTF-numeric]).

### Joint Examples

Condition `E` is an election with outcomes `PARTY_A` and `PARTY_B`. Condition `C` is a numeric condition. The joint outcomes are `(PARTY_A, HI)`, `(PARTY_A, LO)`, `(PARTY_B, HI)` and `(PARTY_B, LO)`. `F = 1`. Each name below stands for the `outcome_collection_id` of that collection.

| Operation       | `inputs`                                             | `outputs`                                         |
| --------------- | ---------------------------------------------------- | ------------------------------------------------- |
| Two-level split | `*`: 100                                             | `PARTY_A∧HI`: 99, `PARTY_A∧LO`: 99, `PARTY_B`: 99 |
| Nested split    | `*`: 1, `PARTY_A`: 100                               | `PARTY_A∧HI`: 100, `PARTY_A∧LO`: 100              |
| Nested merge    | `*`: 1, `PARTY_A∧HI`: 100, `PARTY_A∧LO`: 100         | `PARTY_A`: 100                                    |
| Regroup         | `*`: 1, `PARTY_A∧HI`: 100, `PARTY_B∧HI`: 100         | `HI`: 100                                         |
| Two-level merge | `PARTY_A∧HI`: 100, `PARTY_A∧LO`: 100, `PARTY_B`: 100 | `*`: 99                                           |

Check of the nested split: `in` is 101 on `(PARTY_A, HI)` and `(PARTY_A, LO)`, and 1 on the two outcomes of `PARTY_B`. `out` is 100 on the first two and 0 on the others. So `out(o) == in(o) − 1` for every joint outcome.

## Security Considerations

- **Atomicity**: Convert MUST be atomic — all signatures or none. Duplicate-detection, spent-marking, and signature persistence occur in one transaction.
- **Solvency**: Let `R` be the real collateral the mint holds and `L(o)` the outstanding conditional liability at outcome `o`. The conservation rule forces the per-outcome change `ΔL(o)` to equal the real collateral change `ΔR` minus the retained fee, for every `o`. Since `R ≥ L(o)` holds at inception (every conditional token is backed at face — see [Issuance Invariant](#issuance-invariant)), convert preserves `R ≥ L(o)` for all `o`. No oracle attestation is required: a payoff-preserving conversion cancels all outcome risk.
- **Non-contingent fee / DoS**: Because `F` is retained on every outcome, each convert costs the requester real collateral regardless of the eventual outcome, bounding free operations. Keysets with `input_fee_ppk == 0` make convert free and MUST be rejected for convert (error 13041) unless separate admission control is in force. Mints MAY additionally require [NUT-21][21]/[NUT-22][22] authentication, rate limits, or per-request caps on output count / distinct collections / total amount as defense-in-depth.
- **Privacy**: As with any multi-input operation, the mint observes that all inputs and outputs of one convert are co-owned; a consolidating convert can link previously unlinked tokens.
- **Joint solvency**: In a joint convert, `o` ranges over the joint outcomes of the listed conditions, and the argument above holds for each of them. A nested token is issued by a joint convert, or by a redemption that removes components of a deeper token. Both keep it backed at face on every joint outcome that it covers.
- **Nesting depth**: Mints MUST reject a registration that would create a collection deeper than `max_depth`, and a joint convert that lists more than `max_depth` conditions (error 13051). A collection of depth `d` needs a keyset for each of the `2^d − 1` collections that are made of its components.

### Issuance Invariant

Every conditional token, by any issuance path, MUST be backed by locked collateral at least equal to its face amount. A convert satisfies this. A [NUT-04][04] mint quote pays for collateral only: the mint MUST reject a [NUT-04][04] request with an output in a conditional keyset, root or nested (error 13017). Sub-face or market-priced issuance into a conditional keyset is forbidden — that is a trading operation, not minting, and would break solvency.

## Full-Set and Reserved Key Rules

To keep `"*"` unambiguous, the following [NUT-CTF][CTF] outcome collection rules apply:

- No single outcome collection may cover all of Ω. The full-set payoff vector is represented only as collateral, never as a conditional keyset.
- `"*"` is reserved: it is invalid as an outcome name and as an outcome collection string.

## Error Codes

| Code  | Description                               |
| ----- | ----------------------------------------- |
| 11007 | Duplicate inputs provided                 |
| 12001 | Keyset is not known                       |
| 12002 | Keyset is inactive                        |
| 13014 | No attestation recorded (nested redeem)   |
| 13015 | Nested redemption pays nothing            |
| 13017 | Invalid keyset for collateral/output side |
| 13021 | Condition not found                       |
| 13041 | Convert payoff/fee violation              |
| 13042 | Convert not permitted for this condition  |
| 13043 | Full-set outcome collection               |
| 13046 | EC point operation failed                 |
| 13051 | Invalid parent collection or depth        |

## Mint Info Setting

The [NUT-06][06] `MintMethodSetting`:

```json
{
  "CTF-split-merge": {
    "supported": true,
    "max_depth": <int>
  }
}
```

- `supported`: Boolean indicating support for the convert operation.
- `max_depth` (optional): The largest depth of a collection that the mint supports, and the largest number of conditions in a [joint convert](#joint-convert). An integer from 1 to 255. Default: `1`, which means no nested collections and no joint convert (error 13051). `2` allows collections of two components.

For a complete end-to-end example including registration, convert, trading, and redemption, see the [supplementary material](suppl/CTF-split-merge.md).

[00]: 00.md
[01]: 01.md
[02]: 02.md
[03]: 03.md
[04]: 04.md
[05]: 05.md
[06]: 06.md
[07]: 07.md
[08]: 08.md
[09]: 09.md
[10]: 10.md
[11]: 11.md
[12]: 12.md
[14]: 14.md
[21]: 21.md
[22]: 22.md
[CTF]: CTF.md
[CTF-numeric]: CTF-numeric.md
