# Supplementary: NUT-CTF-split-merge Complete Example

This document provides a full end-to-end example of the CTF convert lifecycle. For the normative specification, see [NUT-CTF-split-merge][CTF-split-merge].

## Complete Example

### Step 1a: Register Condition

First, register the condition via `POST /v1/conditions` ([NUT-CTF][CTF]):

**Request** of `Alice`:

```http
POST https://mint.host:3338/v1/conditions
```

```json
{
  "threshold": 1,
  "tags": [["description", "Will BTC reach $100k by June 2025?"]],
  "announcements": ["fdd824fd<...hex-encoded oracle_announcement TLV...>"],
  "collateral": "sat",
  "outcome_collections": ["YES", "NO"]
}
```

`Bob` responds with:

```json
{
  "condition_id": "a1b2c3d4e5f67890...",
  "keysets": {
    "YES": "00abc123def456",
    "NO": "00def789abc012"
  }
}
```

### Step 2: Split Collateral (convert with `"*"` inputs)

`Alice` wants to participate with 100 sats. A split is a convert whose inputs are collateral under the reserved key `"*"`:

**Request** of `Alice`:

```http
POST https://mint.host:3338/v1/ctf/convert
```

```json
{
  "condition_id": "a1b2c3d4e5f67890...",
  "inputs": {
    "*": [
      {
        "amount": 64,
        "id": "009a1f293253e41e",
        "secret": "random_secret_1",
        "C": "02..."
      },
      {
        "amount": 32,
        "id": "009a1f293253e41e",
        "secret": "random_secret_2",
        "C": "02..."
      },
      {
        "amount": 4,
        "id": "009a1f293253e41e",
        "secret": "random_secret_3",
        "C": "02..."
      }
    ]
  },
  "outputs": {
    "YES": [
      { "amount": 64, "id": "00abc123def456", "B_": "03..." },
      { "amount": 32, "id": "00abc123def456", "B_": "03..." },
      { "amount": 4, "id": "00abc123def456", "B_": "03..." }
    ],
    "NO": [
      { "amount": 64, "id": "00def789abc012", "B_": "03..." },
      { "amount": 32, "id": "00def789abc012", "B_": "03..." },
      { "amount": 4, "id": "00def789abc012", "B_": "03..." }
    ]
  }
}
```

`Bob` responds with:

```json
{
  "signatures": {
    "YES": [
      { "amount": 64, "id": "00abc123def456", "C_": "02..." },
      { "amount": 32, "id": "00abc123def456", "C_": "02..." },
      { "amount": 4, "id": "00abc123def456", "C_": "02..." }
    ],
    "NO": [
      { "amount": 64, "id": "00def789abc012", "C_": "02..." },
      { "amount": 32, "id": "00def789abc012", "C_": "02..." },
      { "amount": 4, "id": "00def789abc012", "C_": "02..." }
    ]
  }
}
```

`Alice` now holds 100 sats of YES tokens and 100 sats of NO tokens.

### Step 3: Trading

`Alice` believes YES will win, so she sells her NO tokens to `Carol` for 40 sats via a normal Cashu token transfer. `Carol` swaps at the mint using a standard [NUT-03][03] swap — all inputs and outputs use the NO conditional keyset. No oracle attestation is needed.

### Step 4: Oracle Attestation

The oracle attests that YES won by publishing a DLC attestation signature on `"YES"`.

### Step 5: Winner Redemption

Any party submits the oracle signatures to `POST /v1/conditions/{condition_id}/attestation` ([NUT-CTF][CTF]), and the mint records YES. `Alice` then redeems her YES tokens via `POST /v1/redeem_outcome`. Inputs use the YES conditional keyset, outputs use a regular keyset. The mint pays from its recorded result and returns regular proofs.

## Conversion Example (negative-risk style)

For a four-outcome condition `Ω = {A, B, C, D}` with registered collections `A|B|C`, `B|C|D`, and `B|C`, a holder of `A|B|C` and `B|C|D` tokens converts to collateral plus a `B|C` token in one call. With `F = 1`:

```http
POST https://mint.host:3338/v1/ctf/convert
```

```json
{
  "condition_id": "a1b2c3d4e5f67890...",
  "inputs": {
    "A|B|C": [
      { "amount": 100, "id": "00abc...", "secret": "s1", "C": "02..." }
    ],
    "B|C|D": [{ "amount": 100, "id": "00bcd...", "secret": "s2", "C": "02..." }]
  },
  "outputs": {
    "*": [{ "amount": 99, "id": "009a1f293253e41e", "B_": "03..." }],
    "B|C": [{ "amount": 100, "id": "00bc0...", "B_": "03..." }]
  }
}
```

Per-outcome: `in = (A:100, B:200, C:200, D:100)`, `out = (A:99, B:199, C:199, D:99)`, so `out(o) == in(o) − 1` for every outcome. `Alice` withdraws 99 sats of spendable collateral (the bundle's guaranteed floor, minus the fee) without any oracle attestation, and keeps a `B|C` position. The mint retains 1 sat on every outcome.

## Nested Example

Condition `E` is an election with the outcomes `PARTY_A` and `PARTY_B`. Condition `C` is a numeric condition ([NUT-CTF-numeric][CTF-numeric]) with the bounds 0 and 100000 and the collections `HI` and `LO`. Both are registered with `sat` collateral, and the mint advertises `max_depth: 2`. `Alice` wants a position that pays only if `PARTY_A` wins **and** the value of `C` is low. `F = 1` in every request.

### Step 1: Create the Nested Keyset

`Alice` repeats the registration of `E` and names the collection `LO` of `C` as the parent:

```http
POST https://mint.host:3338/v1/conditions
```

```json
{
  "threshold": 1,
  "announcements": ["fdd824fd<...hex-encoded oracle_announcement TLV of E...>"],
  "collateral": "sat",
  "outcome_collections": ["PARTY_A"],
  "parent_collection_id": "<outcome_collection_id of LO>"
}
```

`Bob` creates the keyset of `PARTY_A∧LO` and responds with:

```json
{
  "condition_id": "<condition_id of E>",
  "keysets": {
    "PARTY_A": "01dd44ee55ff6600..."
  }
}
```

If the mint charges `registration_fee_per_keyset`, the request also carries `fee` and `outputs` as in a registration. A second request with `"outcome_collections": ["PARTY_A"]` and the parent `HI` creates the keyset of `PARTY_A∧HI`.

### Step 2: Two-Level Split (joint convert)

`Alice` splits 100 sats over the joint outcomes of `E` and `C`. The map keys are collection IDs:

```http
POST https://mint.host:3338/v1/ctf/convert
```

```json
{
  "condition_ids": ["<condition_id of E>", "<condition_id of C>"],
  "inputs": {
    "*": [
      { "amount": 100, "id": "009a1f293253e41e", "secret": "s1", "C": "02..." }
    ]
  },
  "outputs": {
    "<id of PARTY_A∧HI>": [
      { "amount": 99, "id": "01cc33dd...", "B_": "03..." }
    ],
    "<id of PARTY_A∧LO>": [
      { "amount": 99, "id": "01dd44ee...", "B_": "03..." }
    ],
    "<id of PARTY_B>": [{ "amount": 99, "id": "01bb22cc...", "B_": "03..." }]
  }
}
```

`condition_ids` is in ascending order. The three outputs cover each of the four joint outcomes exactly once, so `in = 100` and `out = 99` on every joint outcome. `Alice` sells her `PARTY_A∧HI` and `PARTY_B` tokens and keeps 99 `PARTY_A∧LO`.

### Step 3: First Result

The oracle of `C` attests the value 30000, so the payout ratio of `LO` is 0.70. `Alice` redeems her nested tokens via `POST /v1/redeem_outcome`. The inputs use the keyset of `PARTY_A∧LO` and the outputs use the root keyset of `PARTY_A`, which removes the component `LO`. The payout is `floor(99 * 0.70) = 69`, so `Alice` receives 68 `PARTY_A` tokens after the fee. She now holds an ordinary position in `E`.

### Step 4: Second Result

The oracle of `E` attests `PARTY_A`. `Alice` redeems her 68 `PARTY_A` tokens into the regular keyset and receives 67 sats.

[00]: ../00.md
[02]: ../02.md
[03]: ../03.md
[06]: ../06.md
[CTF]: ../CTF.md
[CTF-numeric]: ../CTF-numeric.md
[CTF-split-merge]: ../CTF-split-merge.md
