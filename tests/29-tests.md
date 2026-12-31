# NUT-29 Test Vectors

## Check endpoint with unknown quotes

The following is an invalid check request containing an unknown quote ID.

```json
{ "quotes": ["known-1", "bogus", "unknown-2"] }
```

Per NUT-29, quote check uses all-or-nothing error handling. If any quote is unknown, the entire request must be rejected.

```json
{
  "code": "UNKNOWN_QUOTE",
  "error": "one or more quote IDs are unknown"
}
```

## Batch mint atomic failure

The following is an invalid batch mint request containing one unknown quote ID, causing the entire batch to fail atomically with no partial minting.

```json
{
  "quotes": ["valid_quote_id", "unknown_quote_id"],
  ...
}
```

Expected behavior:

- The mint rejects the whole request with an error.
- No outputs are signed.
- No quote state is consumed/changed by partial processing.

## Batch mint rejects empty quotes array

The following is an invalid batch mint request with an empty `quotes` array.

```json
{
  "quotes": [],
  "outputs": [{ "amount": 1, "id": "keyset_1", "B_": "<blinded_message>" }]
}
```

Expected behavior:

- The mint rejects the request because `quotes` must be non-empty.
- No outputs are signed.

## Batch mint rejects duplicate quote IDs

The [nutroot batch vector](#nutroot-batch-mint-v3-keysets)'s request with its first quote listed twice. Every field decodes and each signature is a real signature over its input's digest, so the duplicate id is the only defect.

```json
{
  "quotes": ["quote-mint-0002", "quote-mint-0002"],
  "quote_amounts": [5, 3],
  "outputs": [
    {
      "amount": 8,
      "id": "02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871",
      "B_": "026450c8f05b1fb1212011043f6b7307eee22c3b91bc5c8781777b68e3f58713bc"
    }
  ],
  "signatures": [
    "a3ca83ed66d4025153ef9a14c1a4759bdcda93e944087a0ca79787624eff591481198b668309dc6d591bcee6e7a570a0ae995efa637bb5e4291bbe465bc18091",
    "1b30e1312cc16256f762b41101c45259f05c5106abbd840cffcef6fc8a8978a653f30bda3347d1ff1ae93c5f12189c735780e9ab68ed41e774b330f68e4e58c5"
  ]
}
```

Expected behavior:

- The mint rejects the request because quote IDs must be unique (error code `11016`).
- No outputs are signed.

## Batch mint rejects mixed payment methods

The following is an invalid request to `/v1/mint/bolt11/batch` where one quote is bolt11 and one quote is bolt12.

```json
{
  "quotes": [
    "019e6d5a-2347-7000-80fe-07ae8fa79774",
    "019e6d5a-2347-7000-8791-dbfba168f0ad"
  ],
  "quote_amounts": [5, 3],
  "outputs": [{ "amount": 8, "id": "keyset_1", "B_": "<blinded_message>" }]
}
```

Expected behavior:

- The mint rejects the request because all quotes must share the same payment method and match `{method}` in the URL.
- No outputs are signed.

## Batch mint rejects signatures array length mismatch

The following is an invalid batch mint request where `signatures` length does not match `quotes` length.

```json
{
  "quotes": [
    "019e6d5a-2347-7000-80fe-07ae8fa79774",
    "019e6d5a-2347-7000-8791-dbfba168f0ad"
  ],
  "outputs": [
    { "amount": 1, "id": "keyset_1", "B_": "<blinded_message_0>" },
    { "amount": 1, "id": "keyset_1", "B_": "<blinded_message_1>" }
  ],
  "signatures": ["<sig_for_quote_1_only>"]
}
```

Expected behavior:

- The mint rejects the request because `signatures[i]` must exist for each `quotes[i]` when signatures are required.
- No outputs are signed.

## Nutroot batch mint (v3 keysets)

A [v3 batch](../29.md#nutroot-transactions-v3-keysets) is one transaction with every quote as an input, so `signatures[i]` signs quote `i`'s own [NUT-00 input digest](00-tests.md#transaction-transcripts) over the shared transcript. Combining two locked quotes (`quote-mint-0002` for 5 sats, `quote-mint-0003` for 3 sats) into the [NUT-00 mint vector](00-tests.md#transaction-transcripts)'s 8-sat output, locked to the private keys `8140af6b627ddf38f9148c7266dca12d396de9266859648df699727c5b205a99` and `5980da641d9391abed79f528dbea0b85a61cff419bc93bce744d105779413b7a`:

```json
{
  "transcript": "12003d0100010502000f71756f74652d6d696e742d303030320300210292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d20981204000012003d0100010302000f71756f74652d6d696e742d3030303303002102b357c1ec7bdd73e4ede25d68619ee607c632409e89bcc518a82370b3f499615d04000021004b0100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f408710300207fce85d44238da81b57f42bd920d4499848f4f6575c4fe92dc057ba44eb5669d",
  "digest": "08f8a21ffc6ba2fb240e4167e4ef22feb8214f15a8c860a88f2f050fe43c76bf"
}
```

The per-quote digests and signatures; neither signature verifies against the shared `digest` or at the other input:

```json
[
  {
    "quote_id": "quote-mint-0002",
    "lock_pubkey": "0292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d209812",
    "input_id": "8c7f916779dfba1b7ea2e0d3e69d1ee7eed1895af2891406fe8bdb7fbe0f39aa",
    "input_digest": "1bf2ac5e7177891d0f580bcdb474c725e6dd65d38129a15f407e83270171f735",
    "signature": "06b6823d5f5fadb9c456c89e69738e813cabbd55b0a1595575446bf1b9b2ebbbfae5e65ddefe1181f44c8b667aade015ac861d5cd95978ef579a22154926df46"
  },
  {
    "quote_id": "quote-mint-0003",
    "lock_pubkey": "02b357c1ec7bdd73e4ede25d68619ee607c632409e89bcc518a82370b3f499615d",
    "input_id": "f7a60306c44e910fd5dea355541c4a4bb251220690688279bf08e7d19b3e9e45",
    "input_digest": "163fe0ebc0babcf9b69b8b96cd33fee3f82ffe8fdb18042d2cda68c981a01133",
    "signature": "ed330c56a98694acccdb2b73e65d4d3cb5a3d45eeb7b41b203c37ff01d921d35c6e15106fe8a4dc75232233d40ff4482ef8a89988cdcac713e720b9c3f300fad"
  }
]
```
