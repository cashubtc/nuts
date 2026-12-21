# NUT-08: Lightning fee return

`optional`

`depends on: NUT-05`

---

This document describes how the overpaid Lightning fees are handled and extends [NUT-05][05] which describes melting tokens (i.e. paying a Lightning invoice). In short, a wallet includes _blank outputs_ when paying a Lightning invoice which can be assigned a value by the mint if the user has overpaid Lightning fees. This can be the case due to the unpredictability of Lightning network fees. To solve this issue, we introduce so-called _blank outputs_ which are blinded messages with an undetermined value.

The problem is also described in [this gist](https://gist.github.com/callebtc/a6cc0bd2b6f70e081e478147c40fc578).

## Description

Before requesting a Lightning payment as described in [NUT-05][05], `Alice` produces a number of `BlindedMessage`s which are similar to ordinary blinded messages but their value is yet to be determined by the mint `Bob` and are thus called _blank outputs_. The number of necessary blank outputs is `max(ceil(log2(fee_reserve)), 1)` which ensures that there is at least one output if there is any fee. If the `fee_reserve` is `0`, then the number of blank outputs is `0` as well. The blank outputs will contain the overpaid fees that will be returned by the mint to the wallet.

This code calculates the number of necessary blank outputs in Python:

```python
def calculate_number_of_blank_outputs(fee_reserve_sat: int) -> int:
    assert fee_reserve_sat >= 0, "Fee reserve can't be negative."
    if fee_reserve_sat == 0:
        return 0
    return max(math.ceil(math.log2(fee_reserve_sat)), 1)
```

## Example

The wallet wants to pay an invoice with `amount := 100 000 sat` and determines by asking the mint that `fee_reserve` is `1000 sats`. The wallet then provides `101 000 sat` worth of proofs and 10 blank `outputs` to make the payment (since `ceil(log2(1000))=ceil(9.96..)=10`). The mint pays the invoice and determines that the actual fee was `100 sat`, i.e., the overpaid fee to return is `fee_return = 900 sat`. The mint splits the amount `900` into summands of `2^n` which is `4, 128, 256, 512`. The mint inserts these amounts into the blank `outputs` it received from the wallet and generates 4 new promises. The mint then returns these `BlindSignature`s to the wallet together with the successful payment status.

## Wallet flow

The wallet asks the mint for the `fee_reserve` for paying a specific bolt11 invoice of value `amount` by calling `POST /v1/melt/quote/bolt11` as described in [NUT-05][05]. The wallet then provides a `PostMeltBolt11Request` to `POST /v1/melt/bolt11` that has (1) proofs of the value `amount+fee+fee_reserve`, (2) the bolt11 invoice to be paid, and finally, as a new entry, (3) a field `outputs` that has `n_blank_outputs` blinded messages that are generated before the payment attempt to receive potential overpaid fees back to her.

## Mint flow

Here we describe how the mint generates `BlindSignature`s for the overpaid fees. The mint `Bob` returns the field `change` in `PostMeltQuoteBolt11Response` **ONLY IF** `Alice` has previously provided _blank outputs_ for the change **AND** if the `inputs` provided were greater than the `total_amount_paid - fees`.

If the `overpaid_fees = input_amount - fees - total_paid` is positive, `Bob` decomposes it to amounts supported by the keyset, typically `2^n`, and imprints them into the _blank outputs_ provided by `Alice`.

`Bob` then signs these blank outputs (now with the imprinted amounts) and thus generates `BlindSignature`s. `Bob` **MUST** sign them with the keyset of the blank outputs, even if that keyset has been deactivated since the request was accepted (see [NUT-02][02]). `Bob` then returns a payment status to the wallet, and, in addition, all blind signatures it generated for the overpaid fees.

Importantly, while `Bob` does not necessarily return the same number of blind signatures as it received blank outputs from `Alice` (since some of them may be of value 0), `Bob` **MUST** imprint the amounts into the leading blank outputs, **MUST** return all blind signatures with a value greater than 0 in the same order as the blank outputs were received, and **MUST** omit all blind signatures with value 0.

For example, if `Bob` receives 10 blank outputs but the overpaid fees only occupy 4 blind signatures, `Bob` imprints the amounts into the first 4 blank outputs and returns only those 4 blind signatures, omitting the remaining 6 with value 0.

Due to the well-defined order of the returned blind signatures, `Alice` can map the blind signatures returned from `Bob` to the blank outputs it provided so that she can further apply the correct unblinding operations on them.

## Example

**Request** of `Alice`:

```http
POST https://mint.host:3338/v1/melt/bolt11
```

With the data being of the form `PostMeltBolt11Request`:

```json
{
  "quote": <str>,
  "inputs": <Array[Proof]>,
  "outputs": <Array[BlindedMessage]> <-- New
}
```

where the new `outputs` field carries the `BlindedMessages`.

The mint `Bob` then responds with a `PostMeltQuoteBolt11Response`:

```json
{
  "quote": <str>,
  "request": <str>,
  "amount": <int>,
  "unit": <str_enum[UNIT]>,
  "fee_reserve": <int>,
  "state": <str_enum[STATE]>,
  "expiry": <int>,
  "payment_preimage": <str|null>,
  "change": <Array[BlindSignature]> <-- New
}
```

where the new `change` field carries the returned `BlindSignature`s due to overpaid fees.

## Example

Request of `Alice` with curl, paying quote `quote-melt-0002` (amount 5, fee reserve 3) with two blank outputs (the [melt with change vector](tests/00-tests.md#transaction-transcripts)):

```bash
curl -X POST https://mint.host:3338/v1/melt/bolt11 -d \
'{
  "quote": "quote-melt-0002",
  "inputs": [
    {
      "amount": 8,
      "id": "022546ab0a2dee9f79510f4e20a4e3d9e894a97361047c594902573a7e64f9d701",
      "secret": "0240c186f3e19f6f8cd00db81c5266d5c74ddca48ff848efd0e3e125b2846f30d9",
      "C": "a33dd4de26ea950060ae5c45bdc408d72aaf51ba9f4ccdeee4a040df067ca87c799a406fec88c2a328b75b290e27f7b6",
      "witness": "{\"signatures\":[\"8129d244fa8d370a70c511f934788f2327f35739b8a60dac4545f190882a72774a947323ef6399d3e5e16e8687810549c19dcaab054f700caf05cbcd2e9c457b\"]}"
    }
  ],
  "outputs": [
    {
      "amount": 0,
      "id": "022546ab0a2dee9f79510f4e20a4e3d9e894a97361047c594902573a7e64f9d701",
      "B_": "b42a0bcc39598db1dca617aeea6bc367f2566636826dc961a54faae15b3b8d10afc1cb0206e70ab3b0e12c2b9478cd55"
    },
    {
      "amount": 0,
      "id": "022546ab0a2dee9f79510f4e20a4e3d9e894a97361047c594902573a7e64f9d701",
      "B_": "a14669f181e074cc466e2a165c47ab7db5b3939e42b349f1201874033943ef279f36476e627ab1c937e8ea6a76448fc2"
    }
  ]
}'
```

Everything here is the same as in [NUT-05][05] except for `outputs`. `Alice` **MUST** set the `amount` of each blank output to `0`. `Bob` **MUST** reject any other amount, and imprints the amount himself.

If the mint has made a successful payment, it will respond the following.

**Response** `PostMeltQuoteBolt11Response` from `Bob`:

```json
{
  "state": "PAID",
  "payment_preimage": "c5a1ae1f639e1f4a3872e81500fd028bece7bedc1152f740cba5c3417b748c1b",
  "change": [
    {
      "id": "022546ab0a2dee9f79510f4e20a4e3d9e894a97361047c594902573a7e64f9d701",
      "amount": 1,
      "C_": "b8323ba04c279ce45cfd572020ceedd2925f5112769fdc97f8669f9b0e9080d78cc28c1846d59157f8fa6e329c90ad3d"
    },
    {
      "id": "022546ab0a2dee9f79510f4e20a4e3d9e894a97361047c594902573a7e64f9d701",
      "amount": 2,
      "C_": "a5845c6eff7c6eb2a1b17e7579ed880c1b335e137f1527c143b82c7e606f366bee79d7f9937799fb9941f1e9a060c752"
    }
  ]
}
```

The field `change` is an array of `BlindSignatures` that account for the overpaid fees. Notice that the amount has been changed by the mint. `Alice` **MUST** unblind each `BlindSignature` and verify it with the keys of the keyset named by its `id`, as described in [NUT-00][00] and as she does in [NUT-04][04] when minting new tokens, and **MUST NOT** reject change because that keyset is no longer `active`. After generating the `Proofs`, `Alice` stores them in her database.

## Mint info setting

The [NUT-06][06] `nuts` object indicates support for this feature:

```json
{
  "8": {
    "supported": true
  }
}
```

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
[11]: legacy/11.md
[12]: legacy/12.md
