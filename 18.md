# NUT-18: Payment Requests

`optional`

---

This NUT introduces a standardised format for payment requests, that supply a sending wallet with all information necessary to complete the transaction. This enables many use-cases where a transaction is better initiated by the receiver (e.g. point of sale).

## Flow

1. Receiver creates a payment request, encodes it and displays it to the sender
2. Sender scans the request and constructs a matching token
3. Sender sends the token according to the transport specified in the payment request
4. Receiver receives the token and finalises the transaction

## Payment Request

A Payment Request is defined as follows

```json
{
  "i": str <optional>,
  "a": int <optional>,
  "u": str <optional>,
  "s": bool <optional>,
  "m": Array[str] <optional>,
  "mp": bool <optional>,
  "sm": Array[SupportedMethod] <optional>,
  "d": str <optional>,
  "t": Array[Transport] <optional>,
  "nutroot": NutrootOption <optional>
}
```

Here, the fields are

- `i`: Payment id to be included in the payment payload
- `a`: The amount of the requested payment, net of input fees (see [Input fees](#input-fees))
- `u`: The unit of the requested payment (MUST be set if `a` or `sm` is set)
- `s`: Whether the payment request is for single use
- `m`: The mint list from which payment will be accepted
- `mp`: Whether the mint list is advisory (`true`) or strict (`false` or omitted)
- `sm`: A list of `SupportedMethod` entries (e.g. `"bolt11"`, `"bolt12"`, `"onchain"`) that the payee will accept, each with an optional per-method fee
- `d`: A human readable description that the sending wallet will display after scanning the request
- `t`: The method of `Transport` chosen to transmit the payment (can be multiple, sorted by preference)
- `nutroot`: The [locking conditions](#nutroot-locking-v3-keysets) the payee requires

## Mint list

A Payment Request containing a mint list `m` describes the mints the receiver accepts payments from or prefers.

If `m` is set and `mp` is not present, or is `false`, the mint list is strict: the sender MUST only send proofs from these mints, and the receiver SHOULD ignore payments sent from other mints.

If `m` is set and `mp` is `true`, the mint list is preferred: the receiver accepts payments from other mints, but the payer SHOULD use a mint in `m` when possible.

If `m` is not set, `mp` SHOULD be ignored.

## Supported payment methods

If `sm` is set, the payer MUST send ecash from a mint that supports melting the request unit (see [NUT-05][05]) via at least one of the listed payment methods. Each `SupportedMethod` is defined as:

```json
{
  "mn": str,
  "mf": int <optional> // omitted = 0
}
```

- `mn`: the method name (e.g. `"bolt11"`, `"bolt12"`, `"onchain"`)
- `mf`: additional fee, in the request unit, that compensates the receiver for melting out via this method

The per-method fee applies only to payments the receiver may need to melt out of: those from a mint outside `m`, or from any mint if `m` is not set. Payments from a mint in `m` carry no per-method fee.

When a fee applies, the payer owes the lowest `mf` among the listed methods their mint supports, and MUST add it to the requested amount. For example, if the request lists `bolt11` (no fee) and `onchain` (`mf` = 50), a mint supporting both owes nothing, while an onchain-only mint owes 50.

## Input fees

Received proofs cost the receiver an input fee when they are later swapped or melted (see [NUT-02][02]). The requested amount is therefore net of input fees: the payer MUST select proofs such that

`sum(proofs) - input_fee(proofs) >= a + mf (where applicable)`

with `input_fee` computed from the sending mint's keyset `input_fee_ppk` values as described in [NUT-02][02]. This protects the receiver from dust proof sets that are expensive to redeem (e.g. 1000 x 1 sat proofs at 250 ppk would cost the receiver 250 sats to swap).

## Nutroot locking (v3 keysets)

The payment request can include _optional_ locking conditions the payee requires from the payer, so that they can receive payments offline.

> [!IMPORTANT]
> The payee must validate the incoming tokens themselves in order to decide whether they can accept the payment. This includes checking the mint's signature by the [pairing equality](00.md#pairing-based-bls-blind-signatures) and whether the token's conditions satisfy the payee.

A `nutroot` field requests receiver-keyed outputs: every output's secret derives from `k` per [NUT-28][28]. The `NutrootOption` is defined as follows:

```json
{
  "k": str,
  "l": Array[str] <optional>,
  "b": Array[str] <optional>
}
```

- `k`: the payee's static receiver key, 33-byte compressed point hex
- `l`: the requested condition tree as [serialized leaves](10.md#condition-leaves), hex, in slot order
- `b`: the subset of `l`'s keys their owners tag blind-me ([NUT-28][28]); keys not listed are used verbatim

Without `l`, or with an empty one, the request is for plain derived outputs. Every key in `b` **MUST** be a key of `l`; a payer **MUST** refuse a request with one that is not.

A request MAY also carry the legacy [`nut10` option](legacy/18.md). Each proof follows the option for its keyset: `nutroot` on a v3 keyset, `nut10` on a pre-v3 one; a request carrying only one option cannot be paid from the other's keysets, and one carrying neither is unlocked and accepts bearer proofs from any keyset. A payee who publishes both MUST accept payment under either.

`k` **MAY** be the [NUMS point](10.md#the-internal-key) `H`, requesting script-only proofs: the payer derives `K = H + u*G` with a fresh `u` per output in place of blinding `k` at slot 0, and returns `u` in the proof's [spend info](00.md#spend-info). When `k` is the NUMS point, `l` **MUST** hold at least one [spendable leaf](10.md#condition-leaves); a payer **MUST** refuse a NUMS request without one.

The payer's ephemeral public key `E` ([NUT-28][28]) appears in the proof's spend info if and only if a blinding used its keypair: always for a receiver-keyed `k`, and for a NUMS `k` only when `b` is non-empty. A payer **MUST NOT** send an ephemeral that blinded nothing, and the payee **MUST** reject spend info whose `E` presence disagrees with the request.

The payment flow:

1. The payer picks a fresh ephemeral keypair `(e, E)` per output and blinds `k` at slot 0 into the internal key `K` ([NUT-28][28]); a NUMS `k` is offset by a fresh `u` ([NUT-10](10.md#the-internal-key)), with an ephemeral only when `b` tags keys to blind.
2. The payer reproduces the leaves of `l` **byte for byte**, replacing each key tagged in `b` with its slot-blinded form (slots `1..`, transmitted order). A payer that cannot reproduce a leaf exactly **MUST** refuse to pay.
3. The payer computes the tree root and the tweaked secret `P = K + t*G` ([NUT-10](10.md#nutroot-secrets-v3-keysets)), swaps to an output with secret `P`, and sends the proof with spend info holding the transmitted tree, `K`, `u` for a NUMS `k`, and `E` when present.
4. The payee derives the internal key from `E` and her static key (or verifies a NUMS offset with `K - u*G == H`), runs the [receive-time cascade](10.md#receive-time-verification), and **MUST** verify the disclosed tree is exactly the requested tree (see below).

Exactly means the disclosed leaves and `l` match one-to-one, order-insensitive: each disclosed leaf byte-identical to its counterpart, except that each key tagged in `b` is replaced in place by a compressed point. A key's owner, the payee included, **MUST** check that its substituted point is that key's blinding ([NUT-28][28]).

In the [NUT-26][26] encoding, the option travels under its own TLV tag.

## Transport

`Transport` specifies methods for sending the ecash to the receiver. A transport consists of a type and a target.

> [!IMPORTANT]
> The transport can be empty! If the transport is empty, we implicitly assume that the payment will be in-band. An example is X-Cashu where the payment is expected in the HTTP header of a request. We can only hope that the protocol you're using has a well-defined transport.

```json
{
  "t": str,
  "a": str,
  "g": Array[Array[str, str]] <optional>
}
```

- `t`: type of Transport
- `a`: target of Transport
- `g`: optional tags for the Transport

### Tags

Tags are an optional array of `[tag, value, value, ...]` tuples that can be used to specify additional features about the transport. A single tag can have multiple values.

### Transport types

The supported transport types are described below.

#### Nostr

- type: `nostr`
- target: `<nprofile>`
- tags: `[["n", "17"]]`

The `n` tag specifies the NIPs the receiver supports. At least one tag value MUST be specified. For [NIP-17](https://github.com/nostr-protocol/nips/blob/master/17.md) direct messages, the sender sends a `PaymentRequestPayload` as the message content.

#### HTTP POST

- type: `post`
- target: `<endpoint url>`

To execute the payment, the sender makes a `POST` request to the specified endpoint URL with the `PaymentRequestPayload` as the body.

## Payment payload

If not specified otherwise, the payload sent to the receiver is a `PaymentRequestPayload` JSON serialized object as follows:

```json
{
  "id": str <optional>,
  "token": str
}
```

Here, `id` is the payment id (corresponding to `i` in the request), and `token` is a serialized Cashu token as defined in [NUT-00](00.md#serialization-of-tokens) (`cashu[version][token]`, without a `cashu:` URI prefix). The mint URL, currency unit, optional memo, proofs, and any proof metadata (such as [spend info](00.md#spend-info)) are all carried inside `token`.

Payers MUST encode `token` using [V4 tokens](00.md#v4-tokens) (`cashuB`) or a newer token version defined in [NUT-00][00].

Payers SHOULD omit `id` when it has no value, rather than encode it as JSON `null`. Receivers MUST treat a `null` `id` as if the member were omitted.

For backwards compatibility with wallets following [legacy NUT-18](legacy/18.md#payment-payload), receivers MAY also accept the legacy payload format (`mint`, `unit`, `proofs`, and optional `id` and `memo`) for pre-v3 proofs. Payments carrying v3 proofs MUST use the `token` format above, and a payload MUST NOT combine `token` with legacy payload fields (`mint`, `unit`, `proofs`, `memo`); receivers MUST reject payloads that do.

For example:

```json
{
  "id": "a1b2c3d4",
  "token": "cashuBo2FtcWh0dHBzOi8vbWludC50ZXN0YXVjc2F0YXSBomFpSAIlRqsKLe6fYXCBpGFhCGFzeEIwMjQwYzE4NmYzZTE5ZjZmOGNkMDBkYjgxYzUyNjZkNWM3NGRkY2E0OGZmODQ4ZWZkMGUzZTEyNWIyODQ2ZjMwZDlhY1gwoz3U3ibqlQBgrlxFvcQI1yqvUbqfTM3u5KBA3wZ8qHx5mkBv7IjCoyi3WykOJ_e2YnNpoWFrWCCTDIitnchTHBR4YtTvnAmBIA_x9RDAqeHAJNtyWh1Wxg"
}
```

## Encoded Request

The payment request is serialized using CBOR, encoded in `base64_urlsafe`, together with a prefix `creq` and a version `A`:

`"creq" + "A" + base64_urlsafe(CBOR(PaymentRequest))`

### Example

This is an example payment request expressed as JSON:

```json
{
  "i": "b7a90176",
  "a": 10,
  "u": "sat",
  "m": ["https://nofees.testnut.cashu.space"],
  "t": [
    {
      "t": "nostr",
      "a": "nprofile1qy28wumn8ghj7un9d3shjtnyv9kh2uewd9hsz9mhwden5te0wfjkccte9curxven9eehqctrv5hszrthwden5te0dehhxtnvdakqqgydaqy7curk439ykptkysv7udhdhu68sucm295akqefdehkf0d495cwunl5",
      "g": [["n", "17"]]
    }
  ]
}
```

This payment request serializes to:

```sh
creqApWF0gaNhdGVub3N0cmFheKlucHJvZmlsZTFxeTI4d3VtbjhnaGo3dW45ZDNzaGp0bnl2OWtoMnVld2Q5aHN6OW1od2RlbjV0ZTB3ZmprY2N0ZTljdXJ4dmVuOWVlaHFjdHJ2NWhzenJ0aHdkZW41dGUwZGVoaHh0bnZkYWtxcWd5ZGFxeTdjdXJrNDM5eWtwdGt5c3Y3dWRoZGh1NjhzdWNtMjk1YWtxZWZkZWhrZjBkNDk1Y3d1bmw1YWeBgmFuYjE3YWloYjdhOTAxNzZhYQphdWNzYXRhbYF4Imh0dHBzOi8vbm9mZWVzLnRlc3RudXQuY2FzaHUuc3BhY2U=
```

[00]: 00.md
[02]: 02.md
[05]: 05.md
[10]: 10.md
[26]: 26.md
[28]: 28.md
