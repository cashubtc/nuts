# NUT-XX Test Vectors

These examples use [mint quote lookup](../xx.md#signing-the-lookup) with the following mint identity key. All hex values represent bytes. BIP-340 auxiliary randomness is fixed to 32 zero bytes for reproducibility.

```shell
mint_pubkey = 0279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798
```

## One key, default filter

`POST /v1/mint/quote/bolt11/pubkey`

```json
{
  "pubkeys": [
    "02f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9"
  ],
  "pubkey_signatures": [
    "62729d674ebea7f5edce9d751e4777893ddad3e46e965f475ab2dd248648bf30116f22d812261727130463c97e8a2d1b83127318a759d0f6caac0da9f98a0bd1"
  ],
  "timestamp": 1788825600
}
```

```shell
private_key_0 = 0000000000000000000000000000000000000000000000000000000000000003
lookup_request_container = f2005c010006626f6c7431310200210279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f817980300046a9f500004002102f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f905000100
request_digest = 1398762f020bf14d9d726d06fc7fe61dbd14db50d82318471ba4f458dcbf99fc
message = 91a5fd9c3b5eb3ccda536583497afe1e391c366c19e776a59ed6270940d65796
```

## Two keys, mintable quotes only

`POST /v1/mint/quote/bolt11/pubkey`

```json
{
  "pubkeys": [
    "02f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",
    "03fff97bd5755eeea420453a14355235d382f6472f8568a18b2f057a1460297556"
  ],
  "pubkey_signatures": [
    "c97e102f913e81c27cb953e5ef2d3a6f6db942e55846972899f016e144828d83e8754e97caa64d99e7ccb556bc79eb7cff0e96734209bcad4768c9bdc31ba4c4",
    "92a1144d464817d94af5ae7d0d602abbf43cacbfb793e0ba5251d745f3345bf45f9dbbb3ed944c66231b02657862d92c5588faddf17a8d3fabc69c409f872683"
  ],
  "timestamp": 1788825600,
  "only_mintable": true,
  "limit": 1
}
```

```shell
private_key_0 = 0000000000000000000000000000000000000000000000000000000000000003
private_key_1 = 0000000000000000000000000000000000000000000000000000000000000006
lookup_request_container = f2007d010006626f6c7431310200210279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f817980300046a9f500004004202f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f903fff97bd5755eeea420453a14355235d382f6472f8568a18b2f057a146029755605000101
request_digest = 2e83d460c29371cbcd7b2ae7bc1801803a85276bb3bb03ba286d36664ded49e5
message = 80a4c0563662a4f2cda7c95f9d4f3070ac5f7347b029891cb212df87ae96ddf7
```

## Validation cases

Start each case with an unchanged example. Assume the mint supports both payment methods, permits two keys per request and has `now = 1788825600` unless specified otherwise.

| Change                                                          | Expected result                                                 |
| --------------------------------------------------------------- | --------------------------------------------------------------- |
| Set `now` to `1788825300` or `1788825900`                       | Accept at either boundary                                       |
| Set `now` to `1788825299` or `1788825901`                       | Reject outside the window                                       |
| Uppercase the hex keys and signatures                           | Accept with identical transcript bytes                          |
| Set `only_mintable: false` in the first example                 | Accept with identical transcript bytes                          |
| Change `limit` to `2`                                           | Accept with identical transcript bytes                          |
| Change the payment method to `bolt12`                           | Reject the signatures                                           |
| Increase `timestamp` by one second                              | Reject the signatures even though the timestamp is in range     |
| Flip the first key's prefix from `02` to `03`                   | Reject the signatures even though the x-coordinate is unchanged |
| Reverse both arrays in the second example                       | Reject the signatures                                           |
| Omit `only_mintable` from the second example                    | Reject the signatures                                           |
| Remove the second key and its signature from the second example | Reject the remaining signature                                  |
| Replace one signature with a serialized witness                 | Reject the entire request                                       |

## Filter before pagination

For the second example, assume three matching quotes in traversal order with the following amounts:

| Quote | `amount_paid` | `amount_issued` |
| ----- | ------------- | --------------- |
| A     | 10            | 10              |
| B     | 10            | 4               |
| C     | 10            | 0               |

With `limit: 1`, the first page contains B and a non-empty cursor. The second page contains C and `next_cursor: null`. A continuation with the same keys, a fresh timestamp and corresponding signatures succeeds. Changing the filter and signing again with the original cursor fails the cursor check.
