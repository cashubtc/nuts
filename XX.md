# NUT-XX: Bech32m Encoding of Cashu Tokens

`optional`

`depends on: NUT-00`

---

Alice can send Carol a [NUT-00][00] V4 token as a single string of letters and digits. This makes the token easier to select in messaging applications that treat punctuation as word boundaries. A checksum helps detect copying errors. Carol can restore the original `cashuB` string locally, including any Base64 padding.

The encoding carries the same spendable proofs. It works with any unit and requires no change to Bob's mint API. [NUT-26][26] covers payment requests. A request asks for payment, whereas this string carries the payment itself.

## Format

```text
cashub1<pad><payload><checksum>
```

| Field      | Meaning                                                                                          |
| ---------- | ------------------------------------------------------------------------------------------------ |
| `cashub`   | Human-readable part (HRP) for a V4 token                                                         |
| `1`        | Bech32 separator                                                                                 |
| `pad`      | One five-bit word recording the number of trailing `=` characters in the original Base64url text |
| `payload`  | The original V4 CBOR bytes converted to five-bit words                                           |
| `checksum` | Six Bech32m checksum characters covering the HRP, pad word and payload                           |

Use the [BIP-173][173] alphabet and case rules with the [BIP-350][350] Bech32m checksum constant `0x2bc830a3`. The 90-character address limit does not apply. Implementations SHOULD bound input size before decoding. For `n` CBOR bytes the encoded length is `14 + ceil(8n / 5)` characters. This is about 20% longer than Base64url for large payloads.

## Encoding

1. Start with a valid [V4 token][00]. Remove the case-sensitive `cashuB` prefix. Count the trailing `=` characters and decode the remaining Base64url text. Encoders MUST accept both canonical padded and unpadded representations and MUST reject malformed padding or nonzero unused bits.
2. Preserve the decoded CBOR bytes exactly. Encoders MUST NOT reserialize the object, reorder fields or omit optional data.
3. Convert those bytes from eight-bit groups to five-bit words, most significant bit first. Right-pad the final incomplete word with zero bits.
4. Prepend the padding count as a separate word. Values `0`, `1` and `2` encode as `q`, `p` and `z` respectively. Encoders starting directly from CBOR SHOULD use zero.
5. Encode the words with HRP `cashub` and the Bech32m checksum. Encoders SHOULD emit lowercase for text and MAY emit all uppercase for QR codes.

The count preserves an exact text round trip for applications that bind retries to the original serialized token. It is independent of the zero bits added in step 3.

## Decoding

1. Decoders MUST accept all-lowercase and all-uppercase strings and MUST reject mixed case. Verify the HRP and Bech32m checksum before interpreting the data. Reject the original Bech32 checksum variant.
2. Remove the first data word. Reject an absent count, a count above two or an empty payload.
3. Convert the remaining words to bytes, most significant bit first. Reject five or more leftover bits or any nonzero leftover bits.
4. For `n` recovered bytes the count MUST be zero or `(3 - (n mod 3)) mod 3`. Reconstruct the text as `cashuB` followed by unpadded Base64url of the original bytes and exactly the indicated number of `=` characters.
5. Apply [NUT-00][00] V4 validation before accepting the token. Reject malformed CBOR and trailing data. Existing proof and spending-condition checks still apply.

Implementations supporting both encodings MUST preserve the case of the input when selecting a decoder. In particular, `cashuB` is case-sensitive. Lowercasing a V4 string can destroy its payload. Decoders MUST NOT interpret an invalid sharing string as a payment request.

## Example

The first [test vector][vectors] wraps a 211-byte V4 token from [NUT-00][00]. Its unpadded representation begins with `cashub1q`. If Alice instead supplies the same token with two trailing `=` characters, the result begins with `cashub1z`. The payload words are identical and the checksums differ. Either representation transfers the same eight satoshis.

## Interoperability and safety

Wallets supporting this NUT MUST continue to accept `cashuB` and SHOULD offer it when the recipient's capabilities are unknown. Existing protocols that require a NUT-00 string continue to use that string unless they explicitly support this encoding.

Changing the encoding does not refresh, split or duplicate value. Recipients SHOULD redeem the proofs using the usual [swap][03]. Implementations MUST NOT rely on distinct encodings as evidence of distinct payments.

Treat the entire string as sensitive. The checksum provides neither confidentiality nor proof of spendability. Applications SHOULD avoid logging tokens and SHOULD warn users about shared clipboards. A checksum failure MUST result in rejection without automatic correction.

[00]: 00.md
[03]: 03.md
[26]: 26.md
[173]: https://bips.dev/173/
[350]: https://bips.dev/350/
[vectors]: tests/XX-tests.md
