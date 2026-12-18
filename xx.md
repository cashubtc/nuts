# NUT-XX: Attested offline payments

`optional`

`depends on: NUT-18`

---

A receiver has to know two things about incoming proofs: that they are signed by the mint, and that they are still unspent.

The first it can verify by itself: by the [pairing equality](00.md#pairing-based-bls-blind-signatures) on v3 keysets and by [NUT-12][12] DLEQ proofs on pre-v3 keysets. For the second there are three ways, in order of strength:

| Way    | Receiver | Payer             | Assurance                                           |
| ------ | -------- | ----------------- | --------------------------------------------------- |
| Settle | online   | online or offline | Final: the receiver swaps before it counts anything |
| Lock   | offline  | online            | Cryptographic: [NUT-18][18] `nutroot` / `nut10`     |
| Attest | offline  | offline           | Evidence about the payer's wallet app and device    |

This NUT adds the third way, as an `att` option of the [NUT-18][18] payment request. A receiver that can reach the mint does not need it: it sends a request without `att` and swaps what it receives. A receiver that cannot reach the mint asks for evidence, and a payer that cannot reach it either sends bearer proofs together with evidence that they were released by a wallet app that deletes what it sends. The evidence comes in [formats](#formats) that can be added, replaced and retired without changing the rest of this NUT.

> [!IMPORTANT]
> Evidence is not proof that the proofs are unspent. Receivers **MUST** treat a payment as pending until it is swapped, and **SHOULD** limit how much they hold on evidence alone.

## Payment request option

A [NUT-18][18] payment request **MAY** carry an `att` option. It asks for a payment that the receiver can count before it has reached the mint.

```json
{
  "k": str,
  "f": Array[str],
  "exp": int <optional>,
  "mx": int <optional>
}
```

- `k`: a secp256k1 public key of the receiver, 33-byte compressed point hex, generated for this request only
- `f`: the identifiers of the [formats](#formats) the receiver can verify right now, sorted by preference
- `exp`: Unix time in seconds after which the receiver no longer holds the private key of `k`
- `mx`: the largest amount, in unit `u`, that the receiver counts on evidence alone (`u` **MUST** be set if `mx` is set)

`k` is the challenge, the encryption key and the receiver binding at once. The receiver **MUST NOT** reuse it across requests. It **MUST** delete the private key once it has processed a payment for the request, and otherwise after a lifetime that **SHOULD** be at most 120 seconds, measured on its own clock.

`exp` tells a payer that cannot know how old a request is, for example one read from a screen, when that lifetime ends. It is the only place where this NUT compares the clocks of two devices, and devices that have been offline for long do not agree on the time. A receiver that hands each request to the payer directly, and so enforces the lifetime itself, **SHOULD** omit it.

A receiver **MUST** leave a format out of `f` while it is unable to verify it, for example because its revocation data is older than its policy allows. A receiver that can verify none sends the request without `att`. A receiver that can reach the mint and will swap the proofs before it counts them **SHOULD** send it without `att` as well: evidence costs the payer time and bytes that an immediate swap makes worthless.

The receiver **SHOULD** list in `m` only mints whose keysets it has cached, with `mp` unset.

Both sides **MUST** ignore members of `att` they do not know.

## What the payer sends

A request without `att` is paid as [NUT-18][18] specifies. Payers that do not implement this NUT ignore `att` and do the same.

A payer **MUST NOT** pay a request whose `att` carries an `exp` that has passed. Otherwise it takes the first rule that applies:

1. The request carries a locking option of [NUT-18][18] and the payer can reach the mint: it locks, as specified there.
2. The payer can produce evidence in a format from `f`: it sends unlocked proofs with that evidence. It **SHOULD NOT** send more than `mx`.
3. Otherwise it **MUST NOT** send unlocked proofs for this request.

## Digest

`||` is byte concatenation. The label is ASCII, `k` is its 33 raw bytes, a secret is the UTF-8 bytes of the proof's `secret` string. Proofs are taken in the order in which the payload carries them.

```
D = SHA256("cashu-att-pay-v1" || k || SHA256(secret_1) || ... || SHA256(secret_n))
```

`D` commits to the request, through `k`, and to the proofs paid.

## Payment

The payer builds the `PaymentRequestPayload` of [NUT-18][18] from unlocked proofs. Proofs from v3 keysets **MUST** be bearer proofs on a bare key: their [spend info](00.md#spend-info) carries the bearer private key and no other member, and the secret is that key's public key, untweaked. The spend info names this private key `k` too; it is unrelated to the request key `k` of this NUT. Proofs from pre-v3 keysets **MUST** carry their [NUT-12][12] `dleq`. It adds an `att` member that holds the evidence:

```json
{
  "f": str,
  ...
}
```

- `f`: the identifier of the format of this evidence

All other members are defined by the format.

The payer **MUST NOT** send this payload in the clear. It picks a fresh secp256k1 keypair `(e, E)`, encrypts the JSON payload with [NIP-44](https://github.com/nostr-protocol/nips/blob/master/44.md) version 2 using the conversation key of `e` and the x-coordinate of `k`, discards `e`, and sends the following in place of the payload, over the transport of the request or in-band if it has none:

```json
{
  "id": str <optional>,
  "E": str,
  "c": str
}
```

- `id`: the payment id `i` of the request, **MUST** be set if the request has one. It lets a receiver with several open requests find the right key without trying each. It is not authenticated, and the receiver **MUST NOT** use it for anything else.
- `E`: the payer's ephemeral public key, 33-byte compressed point hex
- `c`: the NIP-44 payload

### Sending deletes

A payer **MUST** remove the proofs from its wallet, durably, before the envelope leaves the device. It **MUST NOT** keep a copy it can read, return the proofs to its balance, or pay them to anyone else, whatever happens to the envelope. It **MAY** retransmit the identical envelope.

A payment whose envelope never reaches the receiver, or reaches it after the private key of `k` is gone, is lost. This is the price of a wallet that holds nothing it has sent.

## Receiving

The receiver decrypts `c` with the conversation key of the private key of `k` and the x-coordinate of `E`. It **MUST** reject the payment, and discard the proofs, unless without network access:

1. every proof is from a mint in `m` and its mint signature verifies against cached keys,
2. every proof on a v3 keyset passes [receive-time verification](00.md#receive-time-verification) with spend info that carries the bearer private key and none of `E`, `K`, `tree` or `u`, and
3. no secret occurs twice in the payload, and none has been received before.

The receiver does not swap on receive, so the second check is never implicit: it compares the public key of the bearer private key with the secret as 33-byte compressed encodings, as specified there. A proof that carries any other spend info is not a bearer proof, even if the receiver could spend it: a disclosed tree can hold a path that lets the payer take the proof back.

A payment that passes is the receiver's: it keeps the proofs and **SHOULD** swap them as soon as it can reach the mint. Until then it is in one of two states:

- **pending**: the payment carries evidence in a format the receiver offered in `f`, the evidence passes the [checks](#formats) of that format and the receiver's policy, and the amount held on evidence stays within the receiver's limit. The receiver **MAY** count it as received.
- **unconfirmed**: anything else, including a payment without evidence from a payer that ignores `att`. The receiver **MUST NOT** count it as received.

Evidence in a format the receiver did not offer is no evidence.

Which apps, signing keys, patch levels and revocation data a receiver accepts is its policy. A receiver **MUST** only accept apps that it believes follow the [requirements for attesting wallets](#requirements-for-attesting-wallets).

### Result

Where the transport has a return path, the receiver answers:

```json
{
  "id": str <optional>,
  "s": str,
  "r": str <optional>
}
```

- `id`: the payment id of the request
- `s`: `settled` (swapped at the mint), `pending`, `unconfirmed` or `rejected`
- `r`: a short human readable reason for `unconfirmed` or `rejected`

The payer does nothing with its proofs on any result: they are gone when it sends.

## Requirements for attesting wallets

Evidence vouches for an app. What a receiver trusts when it accepts that app is that the app:

- deletes proofs when it sends them, as specified [above](#sending-deletes);
- cannot recreate them: their secrets are not derived from anything the user can export or restore, so [NUT-13][13] restore and [NUT-09][09] are not offered for these proofs;
- keeps them out of backups and device-to-device transfers, and has no function that exports them;
- sends evidence only from builds distributed to users, never from debuggable ones.

A wallet that cannot meet all of these **MUST NOT** send evidence. It can still pay requests without `att`, and lock.

## Formats

A format defines one kind of evidence. Its definition **MUST** state:

- its identifier, a short ASCII string;
- the members it adds to the payload's `att` object;
- how the evidence commits to `D`, so that it is fresh for this request and covers exactly the proofs paid;
- the checks a receiver **MUST** make, and the policy values it recommends;
- what valid evidence proves and what it does not.

Formats change over time: platforms rotate roots, and a format that was sound becomes forgeable. They are updated as follows.

- **Adding**: a new format takes a new identifier and a row in the table below. It **MAY** be defined in its own NUT. Payers and receivers **MUST** ignore identifiers they do not know, so old wallets are unaffected.
- **Changing**: an identifier is never redefined. A format whose evidence, binding or checks change takes a new identifier. Receivers list the old and the new one in `f` for as long as they accept both; the order of `f` is the receiver's preference and the payer uses the first it can produce.
- **Removing**: a format is marked `deprecated` in the table. Receivers **SHOULD** stop offering it, and a payer left without a usable format falls through the rules of [what the payer sends](#what-the-payer-sends).

Policy values (ages, app lists) are not part of an identifier and can change without a new one.

| Identifier        | Status | Evidence                                      | Defined in                |
| ----------------- | ------ | --------------------------------------------- | ------------------------- |
| `android-rkp`     | active | Android key attestation, remotely provisioned | [below](#android-rkp)     |
| `apple-appattest` | active | Apple App Attest attestation and assertion    | [below](#apple-appattest) |

Binary members are standard base64. Certificates are DER.

### android-rkp

Android hardware-backed [key attestation](https://developer.android.com/privacy-and-security/security-key-attestation) from a device whose attestation keys are remotely provisioned. Chains from factory-provisioned keys are not accepted: those keys are shared by many devices and extracted ones are in circulation.

```json
{
  "f": "android-rkp",
  "certs": Array[str]
}
```

- `certs`: the attestation certificate chain of a key generated for this payment, leaf first, root last

The payer generates a fresh hardware-backed P-256 key with attestation challenge `D` and deletes it. The key signs nothing: its certificate, issued by the device's attestation key with `D` in it, is the evidence.

The receiver **MUST** check that:

1. `certs` is a valid certification path to a pinned Google attestation root, and no certificate in it is revoked or suspended in the receiver's copy of Google's attestation status list;
2. the chain is remotely provisioned: the certificate that issued the leaf carries the provisioning information extension (OID `1.3.6.1.4.1.11129.2.1.30`);
3. the key attestation extension (OID `1.3.6.1.4.1.11129.2.1.17`) appears in the leaf and in no other certificate, and its `attestationChallenge` equals `D`;
4. `attestationSecurityLevel` and `keyMintSecurityLevel` are `TrustedEnvironment` or `StrongBox`, and the hardware-enforced list has `origin` `Generated`;
5. in the hardware-enforced `rootOfTrust`, `deviceLocked` is true and `verifiedBootState` is `Verified`, or `SelfSigned` with a `verifiedBootKey` the receiver trusts;
6. `attestationApplicationId` names a package and signing certificate the receiver accepts.

Recommended policy: status list no older than 7 days; OS, vendor and boot patch levels no older than 6 months.

Valid evidence proves the state of the boot chain when the device started, and which app the operating system says asked the secure hardware for a certificate over `D`. It does not prove that the operating system was not compromised after boot.

### apple-appattest

Apple [App Attest](https://developer.apple.com/documentation/devicecheck/establishing-your-app-s-integrity).

```json
{
  "f": "apple-appattest",
  "certs": Array[str],
  "authData": str,
  "sigAuthData": str,
  "sig": str
}
```

- `certs`: the `x5c` of the key's attestation, leaf first, without the root
- `authData`: the authenticator data of that attestation
- `sigAuthData`: the authenticator data of an assertion made for this payment
- `sig`: the signature of that assertion

The payer attests an App Attest key once, with client data hash

```
A = SHA256("cashu-att-enroll-v1")
```

which needs a connection to Apple, and reuses that attestation. For each payment it generates an assertion with client data hash `D`.

The receiver **MUST** check that:

1. `certs` followed by the pinned Apple App Attestation root is a valid certification path at the leaf's `notBefore`, and every certificate above the leaf is valid now;
2. the leaf's nonce extension (OID `1.2.840.113635.100.8.2`) equals `SHA256(authData || A)`;
3. in `authData`, the RP ID hash is the SHA-256 of an App ID the receiver accepts, the counter is zero, the AAGUID is `appattest` followed by seven zero bytes, and the credential ID is the SHA-256 of the leaf's public key as an uncompressed point;
4. `sigAuthData` has the same RP ID hash and a counter greater than zero;
5. `sig` is a valid ECDSA-SHA256 signature by the leaf's key over the message `SHA256(sigAuthData || D)`.

Apple issues the leaf for a few days only, less than a payer may stay offline. Its `notAfter` is therefore not checked; how old an attestation may be is the receiver's policy.

The receiver does not track the assertion counter from one payment to the next. A replayed assertion signs a `D` that contains a `k` the receiver has already used up.

Recommended policy: attestation no older than 7 days, measured from the leaf's `notBefore`.

Valid evidence proves a genuine Apple device running the named app as signed by its developer. It says nothing about the state of the operating system, so it does not exclude a jailbroken device.

## Interaction with locking options

A request **MAY** carry `att` next to `nutroot` or `nut10`; the payer then chooses by the rules [above](#what-the-payer-sends). Locked proofs are sent as [NUT-18][18] specifies and are not subject to this NUT.

A request that carries `att` and no locking option will receive plain tokens from payers that ignore `att`. The receiver handles those as unconfirmed.

## NUT-26 encoding

In the [NUT-26][26] encoding the option travels under top-level tag `0x0c` as a sub-TLV:

| Sub-Tag | Field  | Type   | Description                                             |
| ------- | ------ | ------ | ------------------------------------------------------- |
| 0x01    | key    | bytes  | `k`, 33 bytes                                           |
| 0x02    | format | string | Format identifier (repeatable, in order; the `f` array) |
| 0x03    | expiry | u64    | `exp`                                                   |
| 0x04    | limit  | u64    | `mx`                                                    |

`key` and at least one `format` are required.

## Notes for wallets

An offline payer cannot swap for change. A wallet that wants to pay offline should hold denominations that cover any amount exactly, for example complete sets of 1 to 512, and must still satisfy `sum(proofs) - input_fee(proofs) >= a`.

Encryption to `k` is required because the attested app only vouches for its own copy of the proofs. Sent in the clear, they can be read off the air or through a relaying device and swapped at the mint before the offline receiver settles. Binding `k` into `D` stops a relay from substituting its own key.

Platform roots, revocation lists and app lists need periodic connectivity to stay current, and some platforms need it to issue evidence at all. A receiver that has been offline for longer than its policy allows offers fewer formats; a payer in the same position can pay only receivers that are online.

[00]: 00.md
[09]: 09.md
[12]: legacy/12.md
[13]: 13.md
[18]: 18.md
[26]: 26.md
