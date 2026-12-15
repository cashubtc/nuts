# NUT-XX: Mint Quote Lookup by Public Key

`optional`

`depends on: NUT-00, NUT-04, NUT-06, NUT-20`

---

A wallet can discover [NUT-20][20] locked mint quotes by payment method and public key, one page at a time. For example, a recovering wallet can derive candidate quote keys using [NUT-20](20.md#deterministic-quote-locking-key-derivation) and look up their quotes without knowing the quote IDs.

> [!NOTE]
>
> Lookup requires a BIP-340 signature directly verifiable against the quote's `pubkey`. A wallet that can sign for a tweaked key can use it. Lookup does not accept [Nutroot script-path witnesses](10.md#script-path), so script-only locks cannot be queried.

## Request

The wallet sends a `POST /v1/mint/quote/{method}/pubkey` request for a payment method as defined in [NUT-04][04].

```http
POST https://mint.host:3338/v1/mint/quote/bolt11/pubkey
```

The request body is a `PostMintQuotesByPubkeyRequest`.

```json
{
  "pubkeys": <Array[str]>,
  "pubkey_signatures": <Array[str]>,
  "timestamp": <int>,
  "only_mintable": <bool>,
  "limit": <int>,
  "cursor": <str|null>
}
```

- `pubkeys` contains the compressed secp256k1 quote lock keys (33 bytes each, hex-encoded).

  > [!IMPORTANT]
  >
  > Batching keys links them and their quotes to the mint. Wallets that use a fresh key per quote for privacy should consider separate scans. Separate scans do not guarantee unlinkability.

- `pubkey_signatures` contains one hex-encoded 64-byte BIP-340 signature per key, in the same order as `pubkeys`.
- `timestamp` is the wallet's current Unix time in whole seconds, a non-negative integer shared by all signatures.
- `only_mintable` (optional, default `false`) restricts results to quotes with `amount_paid > amount_issued` when `true`.
- `limit` (optional) is a positive integer limiting the total number of quotes across all keys on this page. The effective page size is the smaller of `limit` and the mint's `max_page_size`, or `max_page_size` when omitted.
- `cursor` (optional) is an opaque continuation value. Omit it or use `null` to start a new scan.

The wallet can send a signed request saved in `request.json` with curl.

```bash
curl -H 'Content-Type: application/json' --data-binary @request.json \
  https://mint.host:3338/v1/mint/quote/bolt11/pubkey
```

### Signing the lookup

Every key signs the same message. The transcript consists of one lookup request container (`0xF2`) using [NUT-00 TLV encoding](00.md#tlv-encoding). Each field appears exactly once, in ascending order.

| Field | Value                                                                                      |
| ----- | ------------------------------------------------------------------------------------------ |
| `01`  | Payment method from the path, e.g. the UTF-8 bytes of `bolt11`                             |
| `02`  | Mint identity `pubkey` from [NUT-06][06], decoded to 33 compressed secp256k1 bytes         |
| `03`  | `timestamp` as a minimal big-endian integer                                                |
| `04`  | All `pubkeys` decoded and concatenated in request order, 33 bytes per key including parity |
| `05`  | Effective `only_mintable` as one byte, `00` for false or `01` for true                     |

```
request_digest = SHA256(lookup_request_container)
message        = tagged_hash("Cashu_MintQuoteLookup", request_digest)
```

The hash covers the complete outer TLV record, including its type and length. `tagged_hash` follows [NUT-00](00.md#tagged-hashes). The mint uses its own advertised identity key. Hexadecimal input is case-insensitive. Only the decoded bytes enter the transcript. The signatures authorize a scan, so `limit` and `cursor` are excluded.

See the [signing and validation vectors][tests].

### Request validation

The mint **MUST** reject the entire request before signature verification or quote lookup in any of these cases.

- A required field is missing or a field has the wrong type or encoding.
- `timestamp` is negative or `abs(now - timestamp) > 300`, where `now` is the mint's Unix time in whole seconds at receipt.
- The arrays differ in length, are empty or exceed `max_pubkeys`.
- A public key is invalid or duplicated (compare all 33 decoded bytes).
- `limit` is present and not positive.
- The transcript exceeds the [NUT-00][00] TLV length limits.

Requests exceeding `max_pubkeys` **MUST** fail with error code [`11017`][errors]. Wallets **SHOULD** split larger key sets into separate scans.

The mint **MUST** verify each signature over the message above using BIP-340 and the x-coordinate of the corresponding key. If any signature fails, the mint **MUST** reject the entire request without returning quotes.

When rejecting a timestamp, the mint **SHOULD** indicate whether it was missing, invalid or outside the accepted window. A wallet retrying after the window has elapsed needs a fresh timestamp and new signatures from every key.

### Replay protection limits

An observer who captures a signed request can repeat the scan while the mint's time is between `timestamp - 300` and `timestamp + 300`, inclusive. A request dated 300 seconds ahead can therefore remain usable for 600 seconds after receipt.

Expiration does not revoke access to quote IDs already disclosed. Those IDs may still be queried through the ordinary quote status endpoint. Lookup signatures do not authorize minting. Redeeming a locked quote requires separate [NUT-20][20] authorization.

## Response

The mint responds with a `PostMintQuotesByPubkeyResponse`.

```json
{
  "quotes": <Array[MintQuoteResponse]>,
  "next_cursor": <str|null>
}
```

Each `MintQuoteResponse` is the payment method's mint quote response as defined in [NUT-04][04]. Every returned quote **MUST** match the requested payment method and include its `pubkey`. All 33 bytes of that key **MUST** match one of the authenticated keys.

### Pagination

By default, quotes in every payment and issuance state are eligible. With `only_mintable: true`, the mint **MUST** select only quotes with `amount_paid > amount_issued` before applying the page limit. Expiry alone **MUST NOT** exclude a matching quote.

The mint **MUST** return at most the effective page size of quotes. It **MUST** include a non-empty `next_cursor` when more matching quotes remain, or `null` at the end of the scan. An empty result **MUST** have `next_cursor: null`.

To complete a scan, the wallet **MUST** pass each non-null `next_cursor` back unchanged as `cursor`, even after a short page. It **MAY** change `limit` between pages. The mint **MUST** bind the cursor to the payment method, ordered list of decoded keys and effective `only_mintable` value. It **MUST** reject an invalid, expired or mismatched cursor with an error. Cursor format and storage are implementation details.

Every page request **MUST** pass the same timestamp and signature checks as the initial request. A cursor does not authorize access to quotes. The mint **MUST** allow a fresh timestamp and valid new signatures with a valid cursor.

The mint **MUST** traverse quotes in a stable, unique order based on immutable quote IDs. Payment and issuance changes **MUST NOT** change a quote's position. For an unchanged set of matching quotes, following the cursors to completion **MUST** return each quote exactly once. Wallets **SHOULD** deduplicate retries by quote ID and **MUST** follow the [NUT-04][04] rules for stale responses and `updated_at`.

Pagination does not provide a snapshot. A new quote or a quote that becomes mintable behind the cursor can be missed. A quote that becomes fully issued leaves a mintable-only scan. Start a new scan to discover newly eligible quotes or recover from an expired cursor.

## Mint info setting

A mint supporting this NUT **MUST** publish its compressed secp256k1 identity `pubkey` and the lookup settings in its [NUT-06][06] info response.

```json
{
  "nuts": {
    "XX": {
      "supported": <bool>,
      "max_pubkeys": <int>,
      "max_page_size": <int>
    }
  }
}
```

When `supported` is `true`, the mint **MUST** advertise and enforce both limits as positive integers.

- `max_pubkeys` limits the number of keys per request. It **MUST NOT** exceed the mint's [NUT-06][06] `max_array_length` when advertised. The mint **MUST** choose a value that fits the lookup container's two-byte length for its supported methods.
- `max_page_size` limits the number of quotes per response across all requested keys.

Neither limit restricts the total number of quotes recoverable through pagination.

[00]: 00.md
[04]: 04.md
[06]: 06.md
[20]: 20.md
[errors]: error_codes.md
[tests]: tests/xx-tests.md
