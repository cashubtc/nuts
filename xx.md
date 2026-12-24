# NUT-XX: Non-Interactive Mint Delegation on Liveness Failure

`optional`

`depends on: NUT-00, NUT-02, NUT-03, NUT-05, NUT-06, NUT-07, NUT-09, NUT-10`

---

A primary mint **Bob** can nominate one or more delegate mints to redeem its outstanding [v3 proofs][keyset-v3] if it stops renewing a Bitcoin reserve. A delegate **Dave** can claim the reserve without contacting Bob. Redemption requires exclusive custody, sufficient backing and [complete proof state](#consistency-model).

This NUT specifies enrollment, proof-state replication and redemption. The [appendix](#appendix-reserve-construction-informational) illustrates a Taproot reserve.

> [!IMPORTANT]
> Users trust Bob with custody until takeover and the successful claimant thereafter. Delegation cannot guarantee solvency, honest custody or recovery after every outage.

## Trust model

- Delegates mirror events in the background but do not co-sign, receive Bob's reserve key or gate his normal spending.
- Relative timelocks govern when a delegate can claim the reserve. The [redemption rules](#failover-redemption) govern when it can accept proofs.
- Delegates are ordered by increasing delay. Earlier delegates remain eligible as later delays mature. Only a successful spend of the reserve excludes other claims to that output.
- [NUT-00 BLS verification][bls] lets Dave verify an unblinded v3 proof using the original mint's public key for that amount.

## Advertisement

Bob announces its nominees and feed through [NUT-06][06]. Dave lists covered issuers and full keyset IDs in [`delegate_for`](#mint-info-setting). Both parties MUST agree on Bob's identity, [normalized mint URL][00], reserve policy and covered keysets before advertising coverage. The enrolled URL MUST identify exactly one issuer throughout the feed's lifetime.

### Enrollment and rotation

- Bob and every nominee MUST agree on **one** confirmed reserve outpoint for all covered liabilities of Bob. Each nominee MUST independently verify and durably retain the network, outpoint, spending policy, its own signing capability and all data needed to track renewals and claim without Bob. For Taproot this includes the internal key and complete script tree or equivalent verified data for the leaf and control block ([BIP-341][taproot]). Provisioning MAY happen out of band.
- Dave MUST verify Bob's full [NUT-02][02] IDs against the amount keys, unit and fees, retain the keys and final expiry, and support the unit and every spendable [NUT-10 leaf type][leaves] Bob permits for those proofs. Bob MUST stage rotations and new leaf types with all nominees before enabling them for covered keysets. Each nominee MUST verify and persist the new keys and advertise coverage before Bob switches. Until then Bob MAY continue issuing under the previous covered keys.
- Dave MUST retain prior keysets and leaf support through final expiry, or indefinitely if none is set. Enrollment requires a consistent bootstrap of existing spent and pending state. Expired inputs return `12003`. Dave MUST reject keyset IDs shared across issuers, including its own. Ambiguous queries and redemptions return `33001`.

### Reserve authority

Only the current agreed output can authorize recovery. A renewal MUST spend that output by Bob's path and create exactly one successor under the agreed policy. An ambiguous successor MUST suspend both issuance and recovery. All participants MUST follow this chain of confirmed spends from enrollment. Additional deposits count only when consolidated into a successor. A matching address, an unrelated output or a second arrangement MUST NOT confer authority over the same proofs.

Let `H` be the current output's confirmation height and `d` the smallest delay. The earliest claim can confirm at `H + d`. Bob MUST renew early enough for confirmation before that height. A broadcast alone does not reset the delay.

All workers MUST check reserve authority as part of accepting an operation, including after restart. Bob MUST pause new quotes, issuance, swaps and melts against this backing whenever chain status or control is uncertain, or timely renewal can no longer be assured, **at the latest when the next block could include a claim**. Bob MAY lift a precautionary pause only after verifying continued control and enough time to renew before eligibility. Bob MUST persist loss of custody and MUST NOT resume against lost backing, even after restart. Bob MUST reconcile previously accepted operations and publish their state transitions without accepting a second spend or issuing against lost backing.

## Spent-proof firehose

Bob exposes an append-only feed of its v3 ecash proof transitions. Each delegate persists a local mirror. This NUT requires no third-party journal service or per-spend acknowledgement.

Bob MUST authenticate enrolled delegates and restrict the stream, batch and any checkpoint to them over encrypted connections. The parties MAY provision access during enrollment. Public discovery gives no read access. A delegate that also serves as a primary MUST exclude imported events and redemptions of foreign inputs from its own feed. Delegates can still correlate transitions for the same proof and recognize any proof whose `Y` they already know.

### Multiple source mints

A delegate MAY use one local store for every mint it backs. Dave MUST scope mirror entries and local redemptions by the original mint and proof. Each original mint has its own sequence and resume cursor. The source is the mint associated with the advertised feed, not inferred from the event's keyset ID alone. Keyset rotation MUST NOT reset that mint's sequence.

Dave MUST keep the mirror separate from native proofs and local redemptions. Replaying source events MUST NOT clear Dave's reservations or redemptions.

### Proof-state event

The proof identifier is the v3 `Y` from [NUT-07][07]. Compute `Y = hash_to_curve_G1(x)` using [NUT-00][bls], where `x` is the decoded 33-byte compressed secp256k1 public key in [`Proof.secret`][secret-bytes]. Hash the full key, including the parity byte. A proof with conditions uses the tweaked key from [NUT-10][nutroot].

For replication only, Bob and Dave MUST use the [NUT-00 tagged hash][tagged] of Bob's enrolled mint URL (UTF-8, no trailing slash) followed by the 48 compressed bytes of `Y`. Both parties MUST retain the enrolled URL for this feed across endpoint changes. This keeps the [NUT-07][07] lookup value out of the stream.

```shell
proof_hash = tagged_hash("Cashu_DelegationProof", mint_url || Y)
```

A `ProofStateEvent` contains exactly three fields.

```json
{
  "seq": <int>,
  "proof_hash": <hex_str>,
  "state": <"PENDING"|"SPENT"|"UNSPENT">
}
```

- `seq` starts at `0` and MUST increment by exactly one across the issuer's v3 keysets, without gaps, reuse or reordering.
- `proof_hash` is the 32-byte digest encoded as 64 lowercase hex characters.
- `PENDING` reserves an input. `SPENT` is terminal. `UNSPENT` releases a pending input only on definitive failure. A timeout or an unknown payment outcome MUST leave it pending.

Dave MUST authenticate the source and bind the feed to its enrolled issuer. Dave obtains the amount, keyset ID, secret, signature and fresh witness from the redemption request and computes the same `proof_hash` for lookup. [NUT-07][07] witness reporting for Bob's own clients is unchanged.

> [!IMPORTANT]
> The original mint MUST durably record one event for each v3 transition to `PENDING`, `SPENT`, or a released `UNSPENT` state. The proof-state change and its event/sequence MUST commit atomically in the mint's storage. Only committed events may be served. Delivery MAY be asynchronous and replayed; it MUST be recoverable after restart. An in-memory notification alone does not satisfy this requirement. When enabling the feed on an existing database, its initial history MUST include the existing v3 spent/pending records consistently with concurrent transitions.

### Real-time stream (Server-Sent Events)

Dave follows Bob's [Server-Sent Events][sse] stream.

```http
GET https://bob.example/v1/firehose/sse
```

Bob responds with `Content-Type: text/event-stream` and emits one event per transition. The SSE `id` MUST match the `seq` of the JSON event in `data`. This example uses `https://bob.example` and the [NUT-07 example][07] `Y`.

```shell
mint_url (UTF-8 hex) = 68747470733a2f2f626f622e6578616d706c65
Y = 90f53b3088936b80ecfcc065a0746c5c1843ffd4527dbe3b9aba5a6109aed338ddc0f109511e9dfd37342aa99dd816d8
```

```
id: 42
event: proof_state
data: {"seq": 42, "proof_hash": "6399cc078fbb1f01e77c646ef1a90c136fb8c126993147e76334abcb6d883bbb", "state": "PENDING"}
```

**Reconnection.** Dave MUST apply each contiguous event or batch and advance its per-issuer cursor in the same durable transaction. It MUST resume from the last committed cursor `n` using `Last-Event-ID: n`. Bob MUST start at `n + 1`, or at `0` without a cursor. Identical replays have no effect. On a gap, reset or automatic reconnect ahead of the durable cursor, Dave MUST catch up from the first missing sequence via batch before advancing. Conflicting history MUST suspend recovery for that issuer.

If Bob cannot resume at the requested position, it MUST first emit a `reset` with the live range. Published history MUST remain available through the catch-up endpoint.

```
event: reset
data: {"earliest": <int>, "latest": <int>}
```

### Catch-up (HTTP)

Dave can request ranges and individual sequence numbers together to bootstrap its mirror or fill gaps.

```http
POST https://bob.example/v1/firehose/batch
```

```json
{
  "ranges": [
    { "from": <int>, "to": <int> },
    ...
  ],
  "indexes": [ <int>, ... ]
}
```

- `ranges` is an array of inclusive `[from, to]` `seq` ranges. A range that omits `to` means "from `from` up to the latest event", which is how a fresh delegate bootstraps the whole feed (`{ "from": 0 }`).
- `indexes` is an array of individual `seq` values to fetch.

At least one range or index MUST be supplied. Negative sequence numbers and inverted ranges return `33005`. Bob MUST read the events and head from the same committed snapshot. The mint responds with a `FirehoseResponse`:

```json
{
  "events": <Array[ProofStateEvent]>,
  "latest": <int>
}
```

- `events` contains every requested `ProofStateEvent` that exists, ascending by `seq`, with duplicates from overlapping ranges/indexes removed.
- `latest` is the highest committed event sequence, or `-1` for an empty feed. It is an observed head, not a final cutover boundary.

Bob MAY cap the response to a nonempty ascending prefix when matches exist. Dave continues after the last returned sequence. A client MUST ensure it has contiguous `seq` coverage from `0` to `latest` before treating its mirror as caught up to that observed head.

### Consistency checkpoint (optional)

To let a delegate periodically verify its mirror matches the source without replaying the whole feed, the mint MAY expose a checkpoint that buckets the spent set by a prefix of `proof_hash` and returns a Merkle root per bucket:

```http
GET https://bob.example/v1/firehose/checkpoint
```

```json
{
  "seq": <int>,
  "buckets": [
    { "prefix": <hex_str>, "root": <hex_str>, "count": <int> },
    ...
  ]
}
```

`seq` is the sequence number the checkpoint was taken at. A delegate compares each `root` against the same computation over its own mirror; a mismatch identifies which bucket diverged, and the delegate re-syncs it by fetching the affected `seq`s through the catch-up endpoint's `ranges`/`indexes`. The bucketing scheme (prefix length, hashing) is left to implementations and is out of scope for double-spend safety, it is a consistency aid, not a requirement for failover. It covers only the spent subset and MUST NOT be used to establish final-state completeness.

## Failover redemption

Only the delegate whose confirmed claim spends the current reserve on the active chain may redeem. Dave MUST verify its delay, the claim destination, net recovered value after fees and [final proof-state coverage](#consistency-model) before accepting any recovery operation. HTTP unavailability or elapsed time alone cannot authorize redemption. Inactive recovery returns `33002`.

Dave MUST wait for its Bitcoin settlement confirmation depth before allocating backing. It MUST recheck authority when reserving inputs and before starting a new payout or signing operation. If chain status becomes uncertain or confirmation depth falls below that policy, Dave MUST suspend new recovery immediately. It MUST preserve all prior redemptions, pending reservations and issued liabilities, reconcile in-flight payments and cover any shortfall on obligations it accepted. Reconfirmation of the same claim MUST NOT replenish spent or committed backing. If a reorganization replaces a claim or restores a prior reserve, all parties MUST keep affected backing suspended unless they can establish exclusive authority and account for every prior reservation and redemption. This draft defines no transfer between claimants.

Dave MUST keep Bob's verification keys separate from its own [NUT-01][01] and [NUT-02][02] keysets. Foreign keysets appear only in `delegate_for` and MUST NOT be listed or served as Dave's own keys, active or inactive. Dave accepts eligible proofs through [`/v1/swap`][03] or [`/v1/melt/{method}`][05].

For each input proof signed under a Bob keyset, Dave accepts it **only if all** of the following hold:

1. The proof's full `id` uniquely identifies an enrolled, unexpired v3 Bob keyset for which Dave holds verified keys. Unknown or unmirrored keysets submitted for recovery return `33001`.
2. The proof's unblinded signature `C` verifies under [NUT-00][bls]. Dave derives `Y` from the proof's secret bytes and checks `e(C, g2) == e(Y, K)`, where `K` is Bob's BLS public key for the proof's keyset and amount. Invalid proofs use the existing `10001` error.
3. The proof is neither `SPENT` nor `PENDING` in the covered source state, and has not been redeemed or reserved by Dave for Bob. Known spent and pending inputs return `11001` and `11002` respectively. Unknown coverage returns `33002`.
4. The [NUT-00 signing rule][signing-rule] is satisfied for the transaction submitted to Dave, including any [NUT-10][10] spending conditions. Normal transaction checks for units, fees and duplicate inputs also apply.
5. The confirmed reserve recovered for Bob has enough unallocated backing for the operation.

Dave MUST atomically reserve the inputs and corresponding recovery budget before signing outputs or initiating payment. On success it records the inputs as redeemed for Bob. Pending payment outcomes remain reserved until definitively reconciled. The same recovered funds MUST be credited only once across keysets, units and claim transactions. Dave MUST debit the full value of Bob's inputs once, return `33003` on insufficient backing and release reservations only on definitive failure.

Swap outputs and melt change MUST use Dave's own keysets active at [request acceptance][02], including when change is signed after a rotation. Backing assigned to those new liabilities is no longer available for another recovery payment.

### Consistency model

Replication is asynchronous: Bob does not wait for a delegate acknowledgement before normal spending. A contiguous mirror through the last observed `latest` establishes only a published prefix. It does not establish the absence of later spent or pending inputs, and a confirmed reserve claim does not establish feed completeness.

Before accepting recovery, Dave MUST establish coverage of the authoritative final proof state for the claimed reserve period. It MUST reject unresolved pending inputs and MUST NOT infer unspent state from an incomplete or stale mirror. A recovered-reserve cap limits payouts; it is not a substitute for these checks.

**Open requirement:** this draft does not yet specify how to establish that final boundary after an uncoordinated primary failure using only an asynchronous feed. Until that requirement is satisfied, recovery whose eligibility cannot be established MUST remain disabled. This is a safety limitation, not a guarantee of redemption after every outage.

## Wallet considerations

Wallets MUST retain Bob as the issuer. Before relying on recovery, a wallet SHOULD cache Bob's nominations, full keyset IDs, public keys, fees and expiry. It MUST verify that Bob nominated Dave and that Dave's `delegate_for` covers the original issuer and keyset. It MUST resolve short IDs unambiguously under Bob and MUST NOT import Bob's keysets into Dave's native keyset list or rewrite the token URL. Automatic discovery is optional.

Before sending, the wallet MUST durably record both mint identities, the request, output recovery data and any quote ID. It sends the original proofs to Dave with a fresh [NUT-00 witness][signing-rule] for each input, using Dave's outputs or melt quote and any required [Nutroot script path][script-path].

### Delegated proof state

Ordinary [NUT-07][07] requests and [NUT-17][17] subscriptions at Dave refer only to Dave's own proofs. To check Bob's proofs at Dave, wallets MUST use the following query, grouping inputs by full keyset ID. A separate path ensures a mint that only supports NUT-07 cannot silently ignore the issuer context.

```http
POST https://dave.example/v1/delegation/checkstate
```

```json
{
  "id": <hex_str>,
  "Ys": <Array[hex_str]>
}
```

```bash
curl -X POST https://dave.example/v1/delegation/checkstate -H 'Content-Type: application/json' -d '{
  "id": "022546ab0a2dee9f79510f4e20a4e3d9e894a97361047c594902573a7e64f9d701",
  "Ys": ["90f53b3088936b80ecfcc065a0746c5c1843ffd4527dbe3b9aba5a6109aed338ddc0f109511e9dfd37342aa99dd816d8"]
}'
```

```json
{
  "states": [
    { "Y": <hex_str>, "state": <"PENDING"|"SPENT"|"UNSPENT"> }
  ]
}
```

Dave MUST resolve `id` to one enrolled issuer or return `33001`. It MUST return one result per requested `Y` in order, including duplicates. For each `Y`, Dave derives the issuer-specific `proof_hash`. A spend in either the mirror or Dave's redemption records takes precedence, followed by a pending reservation in either. Otherwise Dave MUST return `UNSPENT` if recovery is active and coverage is complete, or fail the entire request with `33002`. Wallets MUST NOT fall back to an unscoped lookup. These states carry no witness data and do not authorize spending.

### Interrupted operations

For covered swaps, mints and melts, the accepting mint MUST durably commit issued signatures, including [change][08], with the corresponding inputs or quote accounting before returning success. The accepting mint MUST support [NUT-09][09] restoration and quote status at its own URL, including in read-only mode after loss of authority. These read-only operations return existing results. Replaying a completed operation MUST NOT create another payment or issuance.

The accepting mint MUST persist each payment attempt before dispatch, reconcile uncertain outcomes with its payment backend and retain pending inputs until a definitive outcome. The accepting mint MUST account for paid but unissued balances and unsigned change separately and retain backing to settle them outside the delegated proof budget. Already signed change is outstanding ecash and MUST NOT be counted twice.

On an interrupted response the wallet MUST attempt to restore existing outputs from the accepting mint using the original blinded messages and check the original [mint][04] or [melt][05] quote where applicable. A spent input alone does not establish receipt of the outputs. The wallet MUST retain unresolved operations and MUST NOT submit the inputs to another mint while the outcome is unknown. It MAY submit the original inputs to Dave after establishing they were released and remain eligible.

Delegation covers proofs already held by the wallet. Dave cannot issue against Bob's paid quotes, reconstruct Bob's missing signatures or settle Bob's unresolved payments. If Bob's operation records are permanently lost, this NUT provides no reconstruction mechanism.

## Circular delegation

A set of mints can each act as delegate for the others, e.g. for three mints:

```
Bob (custodian) -> Dave (delegate) -> Frank (delegate)
Dave (custodian) -> Frank (delegate) -> Bob (delegate)
Frank (custodian) -> Bob (delegate) -> Dave (delegate)
```

A surviving eligible mint may claim an original reserve that has not already been spent, subject to the ownership, state-coverage and backing requirements above. This does not establish recovery after an earlier delegate already claimed the reserve. Successor custody, state transfer and remaining backing after that claim are outside this draft; no unconditional circular 1-of-n recovery is claimed.

## Mint info setting

A mint signals support through [NUT-06][06]. Custodians publish `reserves`, `delegates` and `firehose`. Delegates publish `delegate_for`. Mints may serve both roles.

```json
"nuts": {
  "xx": {
    "supported": true,
    "reserves": [
      {
        "method": "onchain",
        "descriptor": <str|null>,
        "address": <str|null>
      }
    ],
    "delegates": [
      {
        "mint_url": <str>,
        "pubkey": <hex_str>,
        "delay": <int>
      }
    ],
    "firehose": {
      "sse": <str>,
      "http": <str>
    },
    "delegate_for": [
      {
        "mint_url": <str>,
        "keysets": <Array[hex_str]>
      }
    ]
  }
}
```

- A custodian lists exactly one on-chain reserve in `reserves`. Public `descriptor` and `address` hints are optional. Each nominee MUST have the complete [enrollment data](#enrollment-and-rotation) independently.
- `delegates` lists nominees in strictly increasing order of `delay`. Each delay MUST be an integer from `1` through `65535` blocks. Bob MUST choose a first delay that allows a confirmed renewal before eligibility. For [CSV][csv] the script operand MUST encode that block count with all higher bits clear ([BIP-68][sequence]). Each `pubkey` MUST be a distinct, valid [BIP-340][schnorr] x-only secp256k1 reserve key encoded as 64 lowercase hex characters. A [Tapscript][tapscript] leaf MUST push those exact 32 bytes for `OP_CHECKSIG`.
- `firehose` gives the Server-Sent Events stream (`sse`) and the HTTP catch-up/batch (`http`) URLs for this mint's proof-state feed.
- `delegate_for` lists the mints this mint backs and the specific v3 keyset IDs ([NUT-02][02]) it will honor on failover. Wallets use this to discover, ahead of time, where a given mint's tokens can be redeemed if it goes dark.

#### Example

```json
{
  "nuts": {
    "xx": {
      "supported": true,
      "reserves": [
        { "method": "onchain", "address": null, "descriptor": null }
      ],
      "delegates": [
        {
          "mint_url": "https://dave.example",
          "pubkey": "0f747e32c777740298ccf0a398c4fd7f49573453646b0081940d8f9849fc673f",
          "delay": 1008
        },
        {
          "mint_url": "https://frank.example",
          "pubkey": "29ef4720c5b37f75a72a71504617ecc5252bcc0bdcb3696a32c03fbd512f25f5",
          "delay": 1152
        }
      ],
      "firehose": {
        "sse": "https://bob.example/v1/firehose/sse",
        "http": "https://bob.example/v1/firehose/batch"
      },
      "delegate_for": [
        {
          "mint_url": "https://dave.example",
          "keysets": [
            "022546ab0a2dee9f79510f4e20a4e3d9e894a97361047c594902573a7e64f9d701"
          ]
        }
      ]
    }
  }
}
```

## Appendix: Reserve construction (informational)

This section is **non-normative**. It describes a recommended on-chain construction that enforces delegate eligibility delays; the Bitcoin-layer mechanics are outside the wallet↔mint HTTP API. See [NUT-30][30] for related onchain vocabulary.

A mint holds its reserve in a Taproot output that is:

- **Key path:** spendable immediately by the custodian (Bob).
- **Script path:** one leaf per delegate, each timelocked relative to the UTXO age with `OP_CHECKSEQUENCEVERIFY`. The first delegate's leaf becomes spendable after `delay₁` (e.g. ~7 days), the second after `delay₂` (e.g. ~8 days), and so on.

```
Bob reserve (Taproot output):
  key path:
    immediate:     Bob (custodian)
  script path:
    after ~7 days: <delay1> OP_CHECKSEQUENCEVERIFY OP_DROP <Dave pubkey> OP_CHECKSIG
    after ~8 days: <delay2> OP_CHECKSEQUENCEVERIFY OP_DROP <Frank pubkey> OP_CHECKSIG
```

For this construction use transaction version 2 and set the claim input's `nSequence` to the advertised block delay, with all higher bits clear ([BIP-68][sequence], [BIP-112][csv]). The leaf uses the same delay as a minimally encoded script number.

Bob renews by spending the current output back to the same script via the key path. Confirmation of that successor resets every delay. With the example delays above Dave can claim from block `H + 1008` and Frank from `H + 1152`. Both remain eligible until the output is spent.

## Error codes

See [error_codes.md][errors]. Codes defined by this NUT:

| Code  | Description                             |
| ----- | --------------------------------------- |
| 33001 | Proof from unknown or unmirrored keyset |
| 33002 | Delegation not active                   |
| 33003 | Recovered reserve exhausted             |
| 33005 | Firehose sequence out of range          |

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
[17]: 17.md
[30]: 30.md
[bls]: 00.md#pairing-based-bls-blind-signatures
[secret-bytes]: 00.md#secret-bytes
[signing-rule]: 00.md#the-signing-rule
[tagged]: 00.md#tagged-hashes
[keyset-v3]: 02.md#keyset-id-v3
[nutroot]: 10.md#nutroot-secrets-v3-keysets
[script-path]: 10.md#script-path
[leaves]: 10.md#signaling
[errors]: error_codes.md
[sse]: https://html.spec.whatwg.org/multipage/server-sent-events.html
[sequence]: https://bips.dev/68/
[csv]: https://bips.dev/112/
[schnorr]: https://bips.dev/340/
[taproot]: https://bips.dev/341/
[tapscript]: https://bips.dev/342/
