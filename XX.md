# NUT-XX: Bid/Ask Pricing

`optional`

`depends on: NUT-04 NUT-05 NUT-06`

---

A mint holds liquidity separately for each payment method it supports for the same unit. Every mint and melt operation moves value between those holdings.

Today a mint has one price for that service: par, in both directions, for every method. It cannot pay for liquidity on a method that has run short, and it cannot charge more for liquidity on a method that is scarce.

This NUT lets a mint publish two prices per method-unit pair: a `bid` and an `ask`. Both are at or above par.

Prices are stated from the mint's point of view. The mint bids to receive liquidity, which applies to minting, and asks for markup to release liquidity, which applies to melting.

## Definitions

`par` is one unit of ecash for one unit received or sent by the mint, changing the mint's liquidity position for a specific payment method. Prices are stated as a deviation from par, in parts per million (ppm).

`received` is the amount of liquidity the mint obtains in settlement of a mint quote's `request`. For `bolt11` this is the settled invoice amount, for `bolt12` the sum of payments to the offer, and for `onchain` the sum of output values paying the address in eligible transactions. Network fees the payer spends to deliver a payment never reach the mint and are not part of `received`. The total `received` for a mint quote is its `amount_paid` ([NUT-04][04]).

## Prices

A mint publishes two unsigned rates per method-unit pair:

- `bid_ppm` is what the mint adds when it receives value.
- `ask_ppm` is what the mint adds to its charge when it sends value.

Both are not absolute prices, but non-negative premia over par. Because they are unsigned, this NUT cannot express a charge on minting. If some payment method would cost the mint money to receive, such price should be included into its `request`.

The amounts derived from these rates are:

```python
def premium(received: int, bid_ppm: int) -> int:
    return (received * bid_ppm) // 1_000_000      # rounds down

def markup(amount: int, ask_ppm: int) -> int:
    return -((-amount * ask_ppm) // 1_000_000)    # rounds up
```

Both are computed on the payment method side of the operation, never on the ecash side: `received` when minting, and the `amount` delivered to `request` when melting.

Computing a premium on the mintable amount instead, or a markup on the inputs provided, would put the bid and the ask on different scales and make a round trip through a single method profitable by roughly `bid_ppm * ask_ppm`.

Rounding is always toward the mint. Splitting an operation never increases the total premium and never reduces the total markup, so it cannot produce a gain.

### The pricing rule

For every method-unit pair, a mint **MUST** publish and apply:

```text
bid_ppm <= ask_ppm
```

For any fixed snapshot of prices, this rule prevents profitable cycles. No sequence of mint and melt operations at those prices that returns a taker to the method-unit pair it started from can profit, whatever the path, because returning liquidity costs the spread of every pair it passes through.

The rule does not prevent profit from price changes between operations, or from carrying ecash over time.

This includes melt quotes, which [keep their `markup`](#quote-guarantees) after a price change. A taker can hold a melt quote and execute it only if a bid rises. Mints **SHOULD** give melt quotes a short `expiry`, and **SHOULD** consider unexpired ones when they raise a bid.

A mint's prices are typically set from outside the mint. The mint **MUST** validate every price change against this rule before applying it, and **MUST** reject the change as a whole if any method-unit pair would violate it, keeping the prices previously in force. How prices are submitted to the mint is out of scope of the protocol.

The `bid_ppm` of one pair **MAY** exceed the `ask_ppm` of another. This is intended: it is a public offer to move the mint's liquidity from the second pair to the first.

A taker also pays network costs on both operations and [NUT-02][02] input fees on the melt. Mints **MUST NOT** rely on those costs to keep a cycle unprofitable, because they belong to the taker and can approach zero.

### Price uniformity

A mint's price for a method-unit pair **MUST** depend only on the pair, the amount, and the time. It **MUST NOT** depend on the identity of the requester, on authentication, or on any other property of who is asking.

Prices **MAY** change at any time. A change does not affect the `markup` of an existing melt quote (see [Quote guarantees](#quote-guarantees)).

The fields defined here carry one rate per method-unit pair, so they cannot express a price that varies with the amount. A mint using them prices independently of amount.

## Quote guarantees

- **Melt quotes are binding.** `markup` is fixed at quote creation. The mint **MUST NOT** change it before the quote's `expiry`.
- **Mint quotes are indicative**, for every payment method. No premium is guaranteed. Each payment is priced when it is credited, and only the quote response after crediting determines the premium.

> [!IMPORTANT]
>
> A payer can receive only par, even if a non-zero `bid_ppm` was displayed when the payment was sent. This includes onchain payments awaiting confirmation.

Mint quotes are free to create. If they guaranteed a premium, unpaid quotes could exhaust the mint's [premium budget](#safeguards) or commit it beyond that budget.

## Minting

A mint quote response ([NUT-04][04]) **MUST** include two additional fields:

```json
{
  "quote": <str>,
  "bid_ppm": <int>,
  "premium": <int>,
  "amount_paid": <int>,
  "amount_issued": <int>,
  ...
}
```

- `bid_ppm` is the rate that would apply to a payment credited now. It **MAY** differ from the rate shown when the quote was created.
- `premium` is the total premium credited to this quote so far, an unsigned amount in the quote's `unit`. It starts at `0` and never decreases.

When the mint credits a payment of amount `r`, it adds `r` to `amount_paid` and `premium(r, bid_ppm)` to `premium`, in one atomic step and subject to the [cap](#capping-the-premium) and the [premium budget](#safeguards). `amount_paid` does not include the premium.

This NUT adds `premium` to the mintable amount defined in [NUT-04][04]:

```text
mintable amount = amount_paid + premium - amount_issued
```

`amount_issued` can therefore exceed `amount_paid`, by at most `premium`.

This NUT does not change the `request`. A payment method that fixes an amount creates a request for exactly that amount, as it does today.

### Examples

Some payment methods fix the amount to be paid in the quote request, such as [NUT-23][23]. The wallet can estimate the premium, `premium(amount, bid_ppm)`, before paying. A quote for `amount = 10000` starts with `premium = 0`. If `bid_ppm` is `5000` when the payment is credited, the quote has `amount_paid = 10000` and `premium = 50`, and the wallet may issue 10050.

Other payment methods let the payer choose the amount or pay more than once, such as [NUT-30][30] and [NUT-25][25]. Payments of 100000 and 30000, both credited at `bid_ppm = 5000`, give `amount_paid = 130000` and `premium = 650`, and the wallet may issue 130650.

This NUT adds no rules about the `expiry` of a mint quote. A bid is never below par, so a payment credited late can earn a different premium but can never be charged.

### Amount limits

`min_amount` and `max_amount` ([NUT-04][04]) do not count the premium. A mint **MUST NOT** reject a mint request because the premium takes its total above `max_amount`.

### Capping the premium

A `request` whose amount is chosen by the payer can receive any amount, so the premium on it is unbounded unless the mint caps it.

A mint **MUST NOT** pay a premium on more than `max_amount` of `received` per quote, where `max_amount` is the value published for that method-unit pair ([NUT-04][04]). Anything above that is credited at par.

The cap is cumulative over the quote, not per payment.

A mint **MUST NOT** apply a non-zero `bid_ppm` to a method-unit pair for which it publishes no `max_amount`.

At the current rate, a quote can earn at most `premium(max_amount, bid_ppm)`. This is an estimate, not a bound: the rate can rise or fall before a payment is credited.

## Melting

A melt quote response ([NUT-05][05]) includes `markup`, an unsigned amount in the quote's `unit`:

```text
markup = markup(amount, ask_ppm)
```

`ask_ppm` is the mint's ask when the quote is created. `amount` keeps its meaning: what the mint delivers to `request`.

The wallet **MUST** provide inputs of at least:

```text
amount + markup + fee_reserve + input_fee
```

The mint **MUST** reject a melt whose inputs do not cover this total, with error `11005`, even if a signature is also invalid. The inputs are not spent.

### Change

This NUT adds `markup` to `total_paid` as defined in [NUT-08][08]:

```text
total_paid = amount + markup + actual_payment_fee
change     = inputs - input_fee - total_paid
```

`markup` is therefore never returned as change. Unused `fee_reserve` and any inputs above the required total are.

`markup` does not count towards the number of blank outputs. A wallet that provides exactly the required total uses the [NUT-08][08] count. A wallet that provides more **SHOULD** calculate the count from `inputs - input_fee - amount - markup` instead of `fee_reserve`. Change that does not fit into the blank outputs provided is not returned.

## Nutroot transactions (v3 keysets)

This NUT adds `markup` to the amount a melt quote output binds in the [transaction transcript](00.md#the-transaction-transcript):

```text
amount + markup + fee_reserve
```

`fee_reserve` is the fee reserve the request selects, as in [NUT-00](00.md#the-transaction-transcript). Input fees are not part of this amount.

A v3 input signed without the `markup` therefore fails verification. This protects a wallet that ignores `markup` but provides enough inputs to cover it.

Pre-v3 inputs do not bind the `markup`. A mint **MUST** reject a melt with a non-zero `markup` if none of its inputs is on a v3 keyset, with error `10001`. A wallet that holds only pre-v3 proofs can swap them to a v3 keyset first.

A mint **MUST NOT** apply a non-zero `ask_ppm` to a unit for which it has no active v3 keyset. By the [pricing rule](#the-pricing-rule), its `bid_ppm` is then also `0`.

Mint quote inputs are unchanged. They bind the amount being issued, which includes any premium issued. `bid_ppm` and `premium` are not bound separately.

See the [test vectors](tests/XX-tests.md).

## Settings

A mint publishes its current prices in its [NUT-06][06] info response. It **MUST NOT** apply a non-zero price to a method-unit pair it does not publish.

```json
{
  "XX": {
    "methods": [
      { "method": "bolt11", "unit": "sat", "bid_ppm": 5000, "ask_ppm": 6000 },
      { "method": "onchain", "unit": "sat", "bid_ppm": 0, "ask_ppm": 1000 }
    ]
  }
}
```

A pair that is absent has a `bid_ppm` and `ask_ppm` of `0`. Its ask of `0` is then crossed by any published bid above `0`, which is a standing offer the operator may not have intended to make. A mint that publishes a bid **SHOULD** publish every method-unit pair it supports for that unit.

Published prices are valid only at the point of requesting them. They **MAY** change between two requests. Wallets **MUST** use the quote, not published prices, to determine a `markup` or `premium`, subject to [Quote guarantees](#quote-guarantees).

## Wallet behaviour

- Wallets **MUST** include `markup` in the inputs of a melt.
- Wallets **SHOULD** display a non-zero `premium` or `markup`, separately from the amount paid.
- Wallets **SHOULD** compare quoted amounts against published prices, and warn when a `markup` is higher than the published ask predicts.
- Wallets **MAY** use published prices to choose a payment method before requesting a quote.
- Wallets **SHOULD** treat the `bid_ppm` of a mint quote as current rather than guaranteed, and re-check it before paying.
- Wallets **SHOULD** present the premium on a mint quote as an estimate until the payment is credited.

## Mint behaviour

How bids and asks are computed is out of scope. The mint validates the protocol invariants and applies the prices.

### Safeguards

Prices can be wrong because of an operator error, a faulty or compromised pricing source, or manipulated inventory. Mints **SHOULD** enforce the following limits, and **SHOULD NOT** allow them to be changed through the interface that submits prices:

- **Maximum rates:** a highest `bid_ppm` and `ask_ppm` per method-unit pair. A price change that exceeds them is rejected as a whole.
- **Premium budget:** a limit on premiums credited per unit and period, net of markups collected. A premium is an expense of the mint and is not backed by newly received reserves.
- **Price lifetime:** if prices are not refreshed in time, every `bid_ppm` falls to `0`.

A mint that sets a premium budget **MUST** check and debit it atomically with crediting the payment, and **MUST NOT** credit more premium than remains. Once the budget is exhausted, `bid_ppm` is `0`. The premium counts when it is credited, not when it is issued.

## Compatibility

A wallet unaware of this NUT never pays a `markup`. It:

- can mint, up to `amount_paid - amount_issued`. The premium stays mintable on the quote.
- can melt when `markup` is `0`.
- cannot melt when `markup` is non-zero. The melt is rejected and nothing is spent: with `11005` if the inputs do not cover the `markup`, and otherwise because a v3 signature does not bind it or because no input is on a v3 keyset.

There is no capability negotiation. A mint **MAY** return a non-zero `markup` to any client, and **MUST NOT** price a quote by whether the client supports this NUT (see [Price uniformity](#price-uniformity)).

A wallet that recognises `markup` but does not support paying it **SHOULD NOT** execute a quote with a non-zero `markup`.

## Interaction with other NUTs

- [NUT-02][02]: `input_fee_ppk` is unchanged and applies in addition to `markup`.
- [NUT-08][08]: `markup` is part of `total_paid` and is not returned as change.
- [NUT-15][15]: each mint prices its own share of a multi-path payment.
- [NUT-29][29]: unchanged. Batched minting operates on each quote's mintable amount.
- [NUT-30][30]: unchanged. This NUT prices a payment when it is credited, and adds no rules about which payments are credited.

[02]: 02.md
[04]: 04.md
[05]: 05.md
[06]: 06.md
[08]: 08.md
[15]: 15.md
[23]: 23.md
[25]: 25.md
[29]: 29.md
[30]: 30.md
