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
      "B_": "02e68f07f532bd4322d8bde2acf6098bab5f227af44dcc8e2d5c3130158c626d3d"
    }
  ],
  "signatures": [
    "3cfea7126d1c131875c6246c3a30a430ff6a3318d88fd3374b8716ea32d67595f525d8f361f075ecec372ca2a32c9398a0caa4a941c3089ad03a0330b98bcc10",
    "4de297595c60b7247855ba52398ed974d33ae28d396c70810a955baa8632a263b878d7d1e9e12031809a2963d39016ada5b3fd5ec296ecb4dcd2db8a64808d9a"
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
  "transcript": "12003d0100010502000f71756f74652d6d696e742d303030320300210292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d20981204000012003d0100010302000f71756f74652d6d696e742d3030303303002102b357c1ec7bdd73e4ede25d68619ee607c632409e89bcc518a82370b3f499615d04000021004b0100010802002102ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871030020b03915f44903b7cb0e51e767737f547542fbc88c0815593971414c06039d38c7",
  "digest": "d66aa381b2cd123c12e5112d7f834301fcf2fec1e1a94bb139100f70e04e0bf2"
}
```

The per-quote digests and signatures; neither signature verifies against the shared `digest` or at the other input:

```json
[
  {
    "quote_id": "quote-mint-0002",
    "lock_pubkey": "0292905560a6a511a13e383ee27e220aeffc85b7a7bc293e6935b1d3678d209812",
    "input_id": "8c7f916779dfba1b7ea2e0d3e69d1ee7eed1895af2891406fe8bdb7fbe0f39aa",
    "input_digest": "e95260ffc6afce73e595878b418405298bf42346ed606db272104df6bc1b6372",
    "signature": "46988bc450173462c5e2f873804c8df11312b0525c13ca1ddc5a7c622930e1f28c3297cd70c2c2ba6437872bd5b0ce5a2d4f39ef997af1c3ea4f0a1a4ea62ea9"
  },
  {
    "quote_id": "quote-mint-0003",
    "lock_pubkey": "02b357c1ec7bdd73e4ede25d68619ee607c632409e89bcc518a82370b3f499615d",
    "input_id": "f7a60306c44e910fd5dea355541c4a4bb251220690688279bf08e7d19b3e9e45",
    "input_digest": "319d2c6467cc3ef9005b1eca1f4000a6361fe7c7957c5d8ec637b66bbb1b15e7",
    "signature": "ae12f4ba1941f776a28c1ada8c472e1858016a01b1f07e36b7b81c78c40c919d7adfe3fc6616a0e542944b6ef106918b887b293ab9d98b0d815e29ed88c55f37"
  }
]
```
