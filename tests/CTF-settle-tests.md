# NUT-CTF-settle Test Vectors

These test vectors provide reference data for the digests of a joint settlement. All values are hex-encoded.

## Joint ID

### Test 1: `joint_id` of two and of three conditions

```shell
# joint_id = tagged_hash("Cashu_joint_conditions", condition_ids[0] || condition_ids[1] || ...)
# tagged_hash(tag, msg) = SHA256(SHA256(tag) || SHA256(tag) || msg)
# Each condition ID is 32 raw bytes. The list is in ascending order.

# The two conditions of Test 30 of the NUT-CTF-split-merge test vectors
condition_ids: [
  "a1b2c3d4e5f6789012345678901234567890123456789012345678901234abcd",
  "b2c3d4e5f67890123456789012345678901234567890123456789012345678ef"
]
joint_id: e405718900f8a0ea33f6a8873cd9e17612810f60872f8b15e5c690e8b36d614e

# With the third condition of that test
condition_ids: [
  "8264d7b0373740ef0b372e4801c6c63b9228253f263d98bc51001d94757240a4",
  "a1b2c3d4e5f6789012345678901234567890123456789012345678901234abcd",
  "b2c3d4e5f67890123456789012345678901234567890123456789012345678ef"
]
joint_id: 5d197fd7738b726021f88722bf633db2a82059c26b2db07c57be5f54c2e78732
```

## Request Digests

### Test 2: `request_digest` of a joint settlement

```shell
# Two standard participants. Each has one PAY_TO_UNLOCK input.
request: {
  "condition_ids": [
    "1111111111111111111111111111111111111111111111111111111111111111",
    "2222222222222222222222222222222222222222222222222222222222222222"
  ],
  "participants": [
    {
      "inputs": [
        {
          "amount": 9,
          "id": "00bfa73302d12ffd",
          "secret": "[\"PAY_TO_UNLOCK\",{\"data\":\"c189c9414aabf75e58b7d2363f98d59f7d40be0b43988ba923387c6bed4031a1\",\"nonce\":\"0202020202020202020202020202020202020202020202020202020202020202\",\"tags\":[[\"offer_keyset\",\"00bfa73302d12ffd\"],[\"expiry\",\"100\"],[\"refund\",\"194603ffa36356f4a56b7df9371fc3192472351453ec7398b8da8117e7c3e104\"]]}]",
          "C": "02c97ee3d1db41cf0a3ddb601724be8711a032950811bf326f8219c50c4808d3cd"
        }
      ],
      "outputs": [
        {
          "amount": 8,
          "id": "00deadbeef123456",
          "B_": "02194603ffa36356f4a56b7df9371fc3192472351453ec7398b8da8117e7c3e104"
        }
      ]
    },
    {
      "inputs": [
        {
          "amount": 10,
          "id": "00deadbeef123456",
          "secret": "[\"PAY_TO_UNLOCK\",{\"data\":\"4c8bfcb395eb14519c8cf9e93bfcf45521147ae3a897d543552317e6ef07169c\",\"nonce\":\"0101010101010101010101010101010101010101010101010101010101010101\",\"tags\":[[\"offer_keyset\",\"00deadbeef123456\"],[\"expiry\",\"100\"],[\"refund\",\"194603ffa36356f4a56b7df9371fc3192472351453ec7398b8da8117e7c3e104\"]]}]",
          "C": "02194603ffa36356f4a56b7df9371fc3192472351453ec7398b8da8117e7c3e104"
        }
      ],
      "outputs": [
        {
          "amount": 9,
          "id": "00bfa73302d12ffd",
          "B_": "02c97ee3d1db41cf0a3ddb601724be8711a032950811bf326f8219c50c4808d3cd"
        }
      ]
    }
  ]
}

joint_id: 26d74d0805797f971ae7c514f2ad34f54b5093e4f234ffef278d7ae1b6961c04

# Canonical form of each participant record
participant[0]_canonical: {"inputs":[{"C":"02c97ee3d1db41cf0a3ddb601724be8711a032950811bf326f8219c50c4808d3cd","amount":"9","id":"00bfa73302d12ffd","secret":"[\"PAY_TO_UNLOCK\",{\"data\":\"c189c9414aabf75e58b7d2363f98d59f7d40be0b43988ba923387c6bed4031a1\",\"nonce\":\"0202020202020202020202020202020202020202020202020202020202020202\",\"tags\":[[\"offer_keyset\",\"00bfa73302d12ffd\"],[\"expiry\",\"100\"],[\"refund\",\"194603ffa36356f4a56b7df9371fc3192472351453ec7398b8da8117e7c3e104\"]]}]"}],"outputs":[{"B_":"02194603ffa36356f4a56b7df9371fc3192472351453ec7398b8da8117e7c3e104","amount":"8","id":"00deadbeef123456"}]}
participant[1]_canonical: {"inputs":[{"C":"02194603ffa36356f4a56b7df9371fc3192472351453ec7398b8da8117e7c3e104","amount":"10","id":"00deadbeef123456","secret":"[\"PAY_TO_UNLOCK\",{\"data\":\"4c8bfcb395eb14519c8cf9e93bfcf45521147ae3a897d543552317e6ef07169c\",\"nonce\":\"0101010101010101010101010101010101010101010101010101010101010101\",\"tags\":[[\"offer_keyset\",\"00deadbeef123456\"],[\"expiry\",\"100\"],[\"refund\",\"194603ffa36356f4a56b7df9371fc3192472351453ec7398b8da8117e7c3e104\"]]}]"}],"outputs":[{"B_":"02c97ee3d1db41cf0a3ddb601724be8711a032950811bf326f8219c50c4808d3cd","amount":"9","id":"00bfa73302d12ffd"}]}

# req_canonical = joint_id || 32 zero bytes || participant[0]_canonical || participant[1]_canonical
# request_digest = tagged_hash("Cashu/ctf/convert/request", req_canonical)
request_digest: 04aa6f2e1551f0e0de1bd3caa58e15e1dc6dcffcd2262f654d6299cf64347be6
```

### Test 3: The digest commits to the list of conditions

```shell
# The participants of Test 2 in a settlement on one condition:
#   "condition_id": "1111111111111111111111111111111111111111111111111111111111111111"
# req_canonical = condition_id || 32 zero bytes || participant[0]_canonical || participant[1]_canonical
request_digest: 48f6e7b04945ed9fd11700f14740ca13714de6b7c68f45183e60df2565ef6c26

# The participants of Test 2 in a joint settlement over another list:
#   "condition_ids": ["1111111111111111111111111111111111111111111111111111111111111111", "3333333333333333333333333333333333333333333333333333333333333333"]
request_digest: 139e69f9879230d852fbc2bf9acd18efd60cde4b2d63c3c760bce5beac5ea614
```

### Test 4: `coordinator_digest` of a joint settlement

```shell
# The request of Test 2, with this tag appended to the tags of the input of participant 0:
#   ["coordinator_pubkey", "f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9"]
participant[0]_canonical: {"inputs":[{"C":"02c97ee3d1db41cf0a3ddb601724be8711a032950811bf326f8219c50c4808d3cd","amount":"9","id":"00bfa73302d12ffd","secret":"[\"PAY_TO_UNLOCK\",{\"data\":\"c189c9414aabf75e58b7d2363f98d59f7d40be0b43988ba923387c6bed4031a1\",\"nonce\":\"0202020202020202020202020202020202020202020202020202020202020202\",\"tags\":[[\"offer_keyset\",\"00bfa73302d12ffd\"],[\"expiry\",\"100\"],[\"refund\",\"194603ffa36356f4a56b7df9371fc3192472351453ec7398b8da8117e7c3e104\"],[\"coordinator_pubkey\",\"f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9\"]]}]"}],"outputs":[{"B_":"02194603ffa36356f4a56b7df9371fc3192472351453ec7398b8da8117e7c3e104","amount":"8","id":"00deadbeef123456"}]}

# req_canonical = joint_id || 32 zero bytes || participant[0]_canonical || participant[1]_canonical
# coordinator_digest = tagged_hash("Cashu/ctf/convert/coordinator", req_canonical)
coordinator_digest: 1294e2029c37c5f59df0391eeec973a902f78c342dbe45ead60e610e25d273f9
```
