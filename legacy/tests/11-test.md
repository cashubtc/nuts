# NUT-11 Test Vectors

> Vectors for pre-v3 keysets. The current vectors are in [`tests/`](../../tests).

### Multisig Test Vectors

The following `Proof`, with locktime in the past, is spendable via either **Locktime Multisig** or **Refund Multisig**.

```json
{
  "amount": 64,
  "C": "02d7cd858d866fca404b5cb1ffd813946e6d19efa1af00d654080fd20266bdc0b1",
  "id": "001b6c716bf42c7e",
  "secret": "[\"P2PK\",{\"nonce\":\"395162bf2d0add3c66aea9f22c45251dbee6e04bd9282addbb366a94cd4fb482\",\"data\":\"03ab50a667926fac858bac540766254c14b2b0334d10e8ec766455310224bbecf4\",\"tags\":[[\"locktime\",\"21\"],[\"pubkeys\",\"0229a91adec8dd9badb228c628a07fc1bf707a9b7d95dd505c490b1766fa7dc541\",\"033281c37677ea273eb7183b783067f5244933ef78d8c3f15b1a77cb246099c26e\"],[\"n_sigs\",\"2\"],[\"refund\",\"03ab50a667926fac858bac540766254c14b2b0334d10e8ec766455310224bbecf4\",\"033281c37677ea273eb7183b783067f5244933ef78d8c3f15b1a77cb246099c26e\"]]}]"
}
```

#### Valid Locktime Multisig

Has **TWO** valid signatures (`n_sigs = 2`) from the set: `data` + `pubkeys`.

```json
{
  "amount": 64,
  "C": "02d7cd858d866fca404b5cb1ffd813946e6d19efa1af00d654080fd20266bdc0b1",
  "id": "001b6c716bf42c7e",
  "secret": "[\"P2PK\",{\"nonce\":\"395162bf2d0add3c66aea9f22c45251dbee6e04bd9282addbb366a94cd4fb482\",\"data\":\"03ab50a667926fac858bac540766254c14b2b0334d10e8ec766455310224bbecf4\",\"tags\":[[\"locktime\",\"21\"],[\"pubkeys\",\"0229a91adec8dd9badb228c628a07fc1bf707a9b7d95dd505c490b1766fa7dc541\",\"033281c37677ea273eb7183b783067f5244933ef78d8c3f15b1a77cb246099c26e\"],[\"n_sigs\",\"2\"],[\"refund\",\"03ab50a667926fac858bac540766254c14b2b0334d10e8ec766455310224bbecf4\",\"033281c37677ea273eb7183b783067f5244933ef78d8c3f15b1a77cb246099c26e\"]]}]",
  "witness": "{\"signatures\":[\"6a4dd46f929b4747efe7380d655be5cfc0ea943c679a409ea16d4e40968ce89de885d995937d5b85f24fa33a25df10990c5e11d5397199d779d5cf87d42f6627\",\"0c266fffe2ea2358fb93b5d30dfbcefe52a5bb53d6c85f37d54723613224a256165d20dd095768f168ab2e97bc5a879f7c2a84eee8963c9bcedcd39552dbe093\"]}"
}
```

#### Valid Refund Multisig

Has **ONE** valid signature (`n_sigs_refund` is omitted, so equals `1`) from the `refund` tag.

```json
{
  "amount": 64,
  "C": "02d7cd858d866fca404b5cb1ffd813946e6d19efa1af00d654080fd20266bdc0b1",
  "id": "001b6c716bf42c7e",
  "secret": "[\"P2PK\",{\"nonce\":\"395162bf2d0add3c66aea9f22c45251dbee6e04bd9282addbb366a94cd4fb482\",\"data\":\"03ab50a667926fac858bac540766254c14b2b0334d10e8ec766455310224bbecf4\",\"tags\":[[\"locktime\",\"21\"],[\"pubkeys\",\"0229a91adec8dd9badb228c628a07fc1bf707a9b7d95dd505c490b1766fa7dc541\",\"033281c37677ea273eb7183b783067f5244933ef78d8c3f15b1a77cb246099c26e\"],[\"n_sigs\",\"2\"],[\"refund\",\"03ab50a667926fac858bac540766254c14b2b0334d10e8ec766455310224bbecf4\",\"033281c37677ea273eb7183b783067f5244933ef78d8c3f15b1a77cb246099c26e\"]]}]",
  "witness": "{\"signatures\":[\"d39631363480adf30433ee25c7cec28237e02b4808d4143469d4f390d4eae6ec97d18ba3cc6494ab1d04372f0838426ea296f25cb4bd8bddb296adc292eeaa96\"]}"
}
```

### SIG_INPUTS Test Vectors

The following is a `Proof` with a valid signature.

```json
{
  "amount": 1,
  "secret": "[\"P2PK\",{\"nonce\":\"859d4935c4907062a6297cf4e663e2835d90d97ecdd510745d32f6816323a41f\",\"data\":\"0249098aa8b9d2fbec49ff8598feb17b592b986e62319a4fa488a3dc36387157a7\",\"tags\":[[\"sigflag\",\"SIG_INPUTS\"]]}]",
  "C": "02698c4e2b5f9534cd0687d87513c759790cf829aa5739184a3e3735471fbda904",
  "id": "009a1f293253e41e",
  "witness": "{\"signatures\":[\"60f3c9b766770b46caac1d27e1ae6b77c8866ebaeba0b9489fe6a15a837eaa6fcd6eaa825499c72ac342983983fd3ba3a8a41f56677cc99ffd73da68b59e1383\"]}"
}
```

The following is a `Proof` with an invalid signature as it is on a different secret.

```json
{
  "amount": 1,
  "secret": "[\"P2PK\",{\"nonce\":\"859d4935c4907062a6297cf4e663e2835d90d97ecdd510745d32f6816323a41f\",\"data\":\"0249098aa8b9d2fbec49ff8598feb17b592b986e62319a4fa488a3dc36387157a7\",\"tags\":[[\"sigflag\",\"SIG_INPUTS\"]]}]",
  "C": "02698c4e2b5f9534cd0687d87513c759790cf829aa5739184a3e3735471fbda904",
  "id": "009a1f293253e41e",
  "witness": "{\"signatures\":[\"83564aca48c668f50d022a426ce0ed19d3a9bdcffeeaee0dc1e7ea7e98e9eff1840fcc821724f623468c94f72a8b0a7280fa9ef5a54a1b130ef3055217f467b3\"]}"
}
```

The following is a `Proof` with 2 signatures required to meet the multi-signature spend condition.

```json
{
  "amount": 1,
  "secret": "[\"P2PK\",{\"nonce\":\"0ed3fcb22c649dd7bbbdcca36e0c52d4f0187dd3b6a19efcc2bfbebb5f85b2a1\",\"data\":\"0249098aa8b9d2fbec49ff8598feb17b592b986e62319a4fa488a3dc36387157a7\",\"tags\":[[\"pubkeys\",\"0279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798\",\"02142715675faf8da1ecc4d51e0b9e539fa0d52fdd96ed60dbe99adb15d6b05ad9\"],[\"n_sigs\",\"2\"],[\"sigflag\",\"SIG_INPUTS\"]]}]",
  "C": "02698c4e2b5f9534cd0687d87513c759790cf829aa5739184a3e3735471fbda904",
  "id": "009a1f293253e41e",
  "witness": "{\"signatures\":[\"83564aca48c668f50d022a426ce0ed19d3a9bdcffeeaee0dc1e7ea7e98e9eff1840fcc821724f623468c94f72a8b0a7280fa9ef5a54a1b130ef3055217f467b3\",\"9a72ca2d4d5075be5b511ee48dbc5e45f259bcf4a4e8bf18587f433098a9cd61ff9737dc6e8022de57c76560214c4568377792d4c2c6432886cc7050487a1f22\"]}"
}
```

The following is a `Proof` with one signature failing the multi-signature spend condition.

```json
{
  "amount": 1,
  "secret": "[\"P2PK\",{\"nonce\":\"0ed3fcb22c649dd7bbbdcca36e0c52d4f0187dd3b6a19efcc2bfbebb5f85b2a1\",\"data\":\"0249098aa8b9d2fbec49ff8598feb17b592b986e62319a4fa488a3dc36387157a7\",\"tags\":[[\"pubkeys\",\"0279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798\",\"02142715675faf8da1ecc4d51e0b9e539fa0d52fdd96ed60dbe99adb15d6b05ad9\"],[\"n_sigs\",\"2\"],[\"sigflag\",\"SIG_INPUTS\"]]}]",
  "C": "02698c4e2b5f9534cd0687d87513c759790cf829aa5739184a3e3735471fbda904",
  "id": "009a1f293253e41e",
  "witness": "{\"signatures\":[\"83564aca48c668f50d022a426ce0ed19d3a9bdcffeeaee0dc1e7ea7e98e9eff1840fcc821724f623468c94f72a8b0a7280fa9ef5a54a1b130ef3055217f467b3\"]}"
}
```

The following is a `Proof` with a signature from the refund key that is spendable because the locktime is in the past.

```json
{
  "amount": 64,
  "C": "0257353051c02e2d650dede3159915c8be123ba4f47cf33183c7fedd20bd91a79b",
  "id": "001b6c716bf42c7e",
  "secret": "[\"P2PK\",{\"nonce\":\"4bc88ee09d1886c7461d45da205ca3274e1e3d9da2667c4865045cb18265a407\",\"data\":\"03d5edeb839be873df2348785506d36565f3b8f390fb931709a422b5a247ddefb1\",\"tags\":[[\"locktime\",\"21\"],[\"refund\",\"0234ad87e907e117db1590cc20a3942ffdfd5137aa563d36095d5cf5f96bada122\"]]}]",
  "witness": "{\"signatures\":[\"b316c2ff9c15f0c5c3d230e99ad94bc76a11dfccbdc820366a3db7210288f22ef6cedcded1152904ec31056d1d5176d83a2d96df5cd4ff86afdde1c90c63af5e\"]}"
}
```

The following is a `Proof` with a signature from the refund key that is **not** spendable because the locktime is in the future.

```json
{
  "amount": 64,
  "C": "0215865e3b30bdf6f5cdc1ee2c33379d5629bdf2eff2595603d939ff8c65d80586",
  "id": "001b6c716bf42c7e",
  "secret": "[\"P2PK\",{\"nonce\":\"0c3d085898f1abf2b5521035f4d0f4ecf68c6a5109f6bc836833a1188f06be65\",\"data\":\"03206e0d488387a816bbafd957be51b073432c6c7a403ec4c2a0b27647326c5150\",\"tags\":[[\"locktime\",\"99999999999\"],[\"refund\",\"026acbcd0fff3a424499c83ec892d3155c9d1984438659f448d9d0f1af3e92276a\"]]}]",
  "witness": "{\"signatures\":[\"e5b10d7627ab39bd0cefa219c63752a0026aa5ae754b91a0c7ee2596222f87942c442aca2957166a6b468350c09c9968792784d2ae7c42fc91739b55689f4c7a\"]}"
}
```

### SIG_ALL Test Vectors

The signing key for these vectors is the well-known test key:

```
privkey = 0000000000000000000000000000000000000000000000000000000000000001
pubkey  = 0279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798
```

The proofs are signed by keyset `01b8afe98cfccddc07e53fe5f081657f729c322266a1fda00937d27bba3cdf6a82` (unit `sat`) with these public keys:

```
1 03bf42e6a2d532f32ab757a34e1a23c91ed9484edc9fea3908ee139c1830ac29d3
2 03b8636d032ba6b1200048c692f5bcbd8e09453d227092f13de10803202be3f9f0
4 0339a39ec8a7eca3537a81a49c69c47a76a4a093077cb2b5b50bbd1d46990338a2
8 03342facf42f318e6496da181ac57d82592aa098cf96d0fc2f3b3d38cd867de2a7
```

The message hash is `tagged_hash("Cashu_SigAllSig_v1", message)`, where `message` is the typed, length-framed byte string defined in NUT-11. The UTF-8 tag hashes to `c83c413c874b6f3da4c6310558d0d174c56f1a0a034023ae225ab3648e9626b3`. Decode this hex value into the raw 32-byte `tag_hash`; the message hash is `SHA256(tag_hash || tag_hash || message)`.

The following `PostSwapRequest` is signed over the v1 message. The witness carries one signature per accepted message format (v1, then the string format it supersedes); a mint counts ONE unique public key with a valid signature and ignores signatures it cannot verify.

```json
{
  "inputs": [
    {
      "amount": 8,
      "id": "01b8afe98cfccddc07e53fe5f081657f729c322266a1fda00937d27bba3cdf6a82",
      "secret": "[\"P2PK\",{\"nonce\":\"7d544630128e1455d15012e4a88e83d59d89a7c176a73ceab1eda5d4f5744cca\",\"data\":\"0279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798\",\"tags\":[[\"sigflag\",\"SIG_ALL\"]]}]",
      "C": "03c0bdc5da4ffde1f36d261b05106682733217d5eaa0be2fe7288ccf7c4006ee0c",
      "witness": "{\"signatures\":[\"5fba32e9a91078651406bf8afe067ea1e68a03dec3c5ca8ef5ee2afc5be85a0c8ac637ed3789eb1e5bdf00e121b3554026c24112913b685a8a99cb8466bcbd49\",\"48ea05a21c76f089c0a640c02f6cb661c87f0687780cb7b9f3e892974daebad57876c58b9acb15b343b147acda0d20c8bdef6cee10b6cda084ee4080be36a4f4\"]}"
    },
    {
      "amount": 2,
      "id": "01b8afe98cfccddc07e53fe5f081657f729c322266a1fda00937d27bba3cdf6a82",
      "secret": "[\"P2PK\",{\"nonce\":\"2616f858162c6550227c9bee1f480cf0e33941ae0196e3bddd5c80fdaee15f70\",\"data\":\"0279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798\",\"tags\":[[\"sigflag\",\"SIG_ALL\"]]}]",
      "C": "037a12e58c9205ca2e73371b838463fe360138e667ffca3b58c311f62a8d466c67"
    }
  ],
  "outputs": [
    {
      "amount": 8,
      "id": "01b8afe98cfccddc07e53fe5f081657f729c322266a1fda00937d27bba3cdf6a82",
      "B_": "027c9a3f3dae60a2967dfc3aeea06535fff329cbc196842ecc12a5fb66a2eb9087"
    },
    {
      "amount": 2,
      "id": "01b8afe98cfccddc07e53fe5f081657f729c322266a1fda00937d27bba3cdf6a82",
      "B_": "03cd583efc731edcab6935e0a817cec65851ace7ca842396422ff2c0e9db9c49bc"
    }
  ]
}
```

The output hashes `h_j = SHA256(B_j)` are:

```
h_0 = a290f1d36e44a532a9c40ea2c8cebefd4fa685a12b58fb92180bea38cc781714
h_1 = dbc0f7aabcc574dfada0d9cdaba4090810af4a8dd73624a87185ff593e43c71d
```

The corresponding v1 `message` (552 bytes, hex) and its tagged hash `message_hash` are:

```
message = 11000000c05b225032504b222c7b226e6f6e6365223a2237643534343633303132386531343535643135303132653461383865383364353964383961376331373661373363656162316564613564346635373434636361222c2264617461223a22303237396265363637656639646362626163353561303632393563653837306230373032396266636462326463653238643935396632383135623136663831373938222c2274616773223a5b5b22736967666c6167222c225349475f414c4c225d5d7d5d0000002103c0bdc5da4ffde1f36d261b05106682733217d5eaa0be2fe7288ccf7c4006ee0c11000000c05b225032504b222c7b226e6f6e6365223a2232363136663835383136326336353530323237633962656531663438306366306533333934316165303139366533626464643563383066646165653135663730222c2264617461223a22303237396265363637656639646362626163353561303632393563653837306230373032396266636462326463653238643935396632383135623136663831373938222c2274616773223a5b5b22736967666c6167222c225349475f414c4c225d5d7d5d00000021037a12e58c9205ca2e73371b838463fe360138e667ffca3b58c311f62a8d466c6721000000010800000020a290f1d36e44a532a9c40ea2c8cebefd4fa685a12b58fb92180bea38cc78171421000000010200000020dbc0f7aabcc574dfada0d9cdaba4090810af4a8dd73624a87185ff593e43c71d
message_hash = 211b753e260375ce45e36b2a1e90d60b0a589f3f8c701d1913930c47b5244e53
```

A swap has no `melt` record, so `message` ends with the last output record.

For a melt of quote `9d745270-1405-46de-b5c5-e2762b4f5e00` with the same inputs and outputs, the v1 `message` (593 bytes, hex) and its tagged hash `message_hash` are:

```
message = 11000000c05b225032504b222c7b226e6f6e6365223a2237643534343633303132386531343535643135303132653461383865383364353964383961376331373661373363656162316564613564346635373434636361222c2264617461223a22303237396265363637656639646362626163353561303632393563653837306230373032396266636462326463653238643935396632383135623136663831373938222c2274616773223a5b5b22736967666c6167222c225349475f414c4c225d5d7d5d0000002103c0bdc5da4ffde1f36d261b05106682733217d5eaa0be2fe7288ccf7c4006ee0c11000000c05b225032504b222c7b226e6f6e6365223a2232363136663835383136326336353530323237633962656531663438306366306533333934316165303139366533626464643563383066646165653135663730222c2264617461223a22303237396265363637656639646362626163353561303632393563653837306230373032396266636462326463653238643935396632383135623136663831373938222c2274616773223a5b5b22736967666c6167222c225349475f414c4c225d5d7d5d00000021037a12e58c9205ca2e73371b838463fe360138e667ffca3b58c311f62a8d466c6721000000010800000020a290f1d36e44a532a9c40ea2c8cebefd4fa685a12b58fb92180bea38cc78171421000000010200000020dbc0f7aabcc574dfada0d9cdaba4090810af4a8dd73624a87185ff593e43c71d220000002439643734353237302d313430352d343664652d623563352d653237363262346635653030
message_hash = d30001353eb216fa9f9296bbe10be23defcd3bd2a567d89e212d586d573ddf7e
```

A valid signature on the melt message by the test key is:

```
b5ef213225d90a16ea651b8ad1eca10eefcdfe973dcd33796677b7122dcbadc069ce64e7196d8ad5951411202471e560ef2e949b91509db6b2345c970c50149d
```
