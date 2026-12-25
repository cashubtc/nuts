# NUT-XX Test Vectors

## Melt with markup

Proof, keyset, blank outputs and conventions are those of the [NUT-00 transaction transcript vectors](00-tests.md#transaction-transcripts).

Paying melt quote `quote-melt-0004` (amount 5, fee reserve 2, markup 1) with the 8-sat proof and the two [NUT-08](../08.md) blank outputs of the melt with change vector. The melt quote output commits `8`, the amount plus the markup plus the fee reserve:

```
22 0016 | 01 0001 08 | 02 000f 71756f...303034
```

```json
{
  "transcript": "11008e01000108020021022546ab0a2dee9f79510f4e20a4e3d9e894a97361047c594902573a7e64f9d70103003090f53b3088936b80ecfcc065a0746c5c1843ffd4527dbe3b9aba5a6109aed338ddc0f109511e9dfd37342aa99dd816d8040030a33dd4de26ea950060ae5c45bdc408d72aaf51ba9f4ccdeee4a040df067ca87c799a406fec88c2a328b75b290e27f7b621004a010000020021022546ab0a2dee9f79510f4e20a4e3d9e894a97361047c594902573a7e64f9d701030020567b4ba980dd0c51c80919633b384c0764b30e5250c4a8b8e3957c9f4208cdee21004a010000020021022546ab0a2dee9f79510f4e20a4e3d9e894a97361047c594902573a7e64f9d7010300200081a8744c8f3309419a09b08f3ae7e8cdaaaaad64309b78f6fd91f61dfaf5022200160100010802000f71756f74652d6d656c742d30303034",
  "digest": "d982d71d4968ebdcf75f39017a4307902dc7fb58efce8663e958ac781ae0b2d0",
  "input_id": "194bd20817e5806bbe198206e63938c8f0ad38a0d89af2179bb517e24caf1db2",
  "input_digest": "8196b62dfe63468a4ff7ad4e2ac3940359fbd2a651b25ac992413d7926a6ab9a"
}
```

and the input's key-path witness over its `input_digest` is:

```json
{
  "signatures": [
    "e2073c222208feec980a043ed65658f42f1f395df81952fcc413d25717341009980e272fc53c231dc59f2ad8f5c4b6d1a915cccec185ea9ac79a8c9e588238dd"
  ]
}
```

### Markup not signed

A wallet that ignores the markup commits `7` for the same request, the amount plus the fee reserve. Its inputs cover the required total of `8`, so the melt is not rejected as unbalanced:

```json
{
  "transcript": "11008e01000108020021022546ab0a2dee9f79510f4e20a4e3d9e894a97361047c594902573a7e64f9d70103003090f53b3088936b80ecfcc065a0746c5c1843ffd4527dbe3b9aba5a6109aed338ddc0f109511e9dfd37342aa99dd816d8040030a33dd4de26ea950060ae5c45bdc408d72aaf51ba9f4ccdeee4a040df067ca87c799a406fec88c2a328b75b290e27f7b621004a010000020021022546ab0a2dee9f79510f4e20a4e3d9e894a97361047c594902573a7e64f9d701030020567b4ba980dd0c51c80919633b384c0764b30e5250c4a8b8e3957c9f4208cdee21004a010000020021022546ab0a2dee9f79510f4e20a4e3d9e894a97361047c594902573a7e64f9d7010300200081a8744c8f3309419a09b08f3ae7e8cdaaaaad64309b78f6fd91f61dfaf5022200160100010702000f71756f74652d6d656c742d30303034",
  "digest": "59bdfc8b5a6086fe8a2ef59686d571bdda2e511d763b1e91ee4489c207627563",
  "input_id": "194bd20817e5806bbe198206e63938c8f0ad38a0d89af2179bb517e24caf1db2",
  "input_digest": "50bd6641fa02229c95e5a831fd41486f8feb8a17f0dc95921b1eb6b063afe071"
}
```

Its witness is valid for this `input_digest`, but **MUST** be rejected for the melt above:

```json
{
  "signatures": [
    "32fb2f8197479e082d6e75d3f453781665b7cd80b71759a37d7da22ef7be5ed9db708d28b76e576fc34e00c262885457ec4c12de52a69974fe14f4d10cd4a639"
  ]
}
```
