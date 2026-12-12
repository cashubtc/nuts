# NUT-XX: SHRINCS leaves

`optional`

`depends on: NUT-10`

---

Leaf version `0x01` is a [NUT-10](10.md#condition-leaves) condition leaf whose keys are [SHRINCS][shrincs] public keys. SHRINCS is a signature scheme built from SHA-256 alone.

## Leaves

Version `0x01` has every version `0x00` leaf type that carries `keys`, with the same type numbers, fields and satisfaction rules. Its `keys` field holds SHRINCS public keys:

| Field  | Type   | Value                                                |
| ------ | ------ | ---------------------------------------------------- |
| `keys` | `0x04` | concatenated 48-byte SHRINCS public keys, one record |

`keys` **MUST** list at least one key, and a repeated key **MUST** be rejected.

## Signatures

A [script-path](10.md#script-path) witness for a version `0x01` leaf carries SHRINCS signatures, each `signatures` entry in lowercase hex. An entry is valid for a listed key when [`shrincs_verify`][verify] accepts it:

```
ctx = 43617368755f4e7574726f6f74536372697074    # the UTF-8 bytes of "Cashu_NutrootScript"
shrincs_verify(message = script_digest, signature, ctx, shrincs_pubkey = key)
```

Mints **MAY** reject a serialized witness longer than 120000 characters; every valid witness fits when compactly encoded.

A wallet **MUST NOT** sign two script digests with one stateful counter value of a key, and **MUST** sign on the stateless path when it cannot vouch for a key's counter, eg after a restore from seed ([On Managing State][state]).

> [!CAUTION]
>
> A SHRINCS key listed in several proofs is linkable by a mint, and requires careful counter management. Two signatures under one counter value let anyone holding both forge a third.

## Signaling

A mint implementing the version lists each leaf type it accepts in its NUT-10 [`leaves`](10.md#signaling), eg `0101` for `threshold`.

[shrincs]: https://github.com/SHRINCS/shrincs-bip/blob/ab78e53e09736576adc53a76a0e6aa0efbc8b6b7/SHRINCS.md
[state]: https://github.com/SHRINCS/shrincs-bip/blob/ab78e53e09736576adc53a76a0e6aa0efbc8b6b7/SHRINCS.md#on-managing-state
[verify]: https://github.com/SHRINCS/shrincs-bip/blob/ab78e53e09736576adc53a76a0e6aa0efbc8b6b7/SHRINCS.md#shrincs_verify
