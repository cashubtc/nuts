# NUT-02 Test Vectors

## Version 3

The following keysets and corresponding keyset IDs are correct. A V3 keyset ID does not commit `final_expiry`: vector 2 lists one and its ID is unchanged by it.

### Vector 1

- Keyset id: `02ae658de850edb6c577cabf95bcada9c75094b60ffde4b10b8424fda9a8f40871`
- Unit: `sat`

Keys:

```json
{
  "1": "025cbdf0646e5db4eaa398f365f2ea7a0e3d419b7e0330e39ce92bddedcac4f9bc",
  "2": "03f28773c2d975288bc7d1d205c3748651b075fbc6610e58cddeeddf8f19405aa8",
  "4": "02c44d12c7065d812e8acf28d7cbb19f9011ecd9e9fdf281b0e6a3b5e87d22e7db",
  "8": "02290798c2b6476830da12fe02287e9e777aa3fba1c355b17a722d362f84614fba"
}
```

### Vector 2

- Keyset id: `020603eea0af9b2b534c32018f788a2d106298c4b175c87baed37dd8edd5ede5ed`
- Unit: `sat`
- Input fee ppk: `100`
- Final expiry: `2000000000`

Keys:

```json
{
  "1": "025cbdf0646e5db4eaa398f365f2ea7a0e3d419b7e0330e39ce92bddedcac4f9bc",
  "2": "03f28773c2d975288bc7d1d205c3748651b075fbc6610e58cddeeddf8f19405aa8",
  "4": "02c44d12c7065d812e8acf28d7cbb19f9011ecd9e9fdf281b0e6a3b5e87d22e7db",
  "8": "02290798c2b6476830da12fe02287e9e777aa3fba1c355b17a722d362f84614fba"
}
```

### Vector 3

- Keyset id: `02237a949cecc3b0dbb1df4727b403c55b436cb2561d530a5a483ca303e3a573f3`
- Unit: `sat`

Keys:

```json
{
  "1": "025cbdf0646e5db4eaa398f365f2ea7a0e3d419b7e0330e39ce92bddedcac4f9bc",
  "2": "03f28773c2d975288bc7d1d205c3748651b075fbc6610e58cddeeddf8f19405aa8",
  "4": "02c44d12c7065d812e8acf28d7cbb19f9011ecd9e9fdf281b0e6a3b5e87d22e7db",
  "8": "02290798c2b6476830da12fe02287e9e777aa3fba1c355b17a722d362f84614fba",
  "16": "02c40747cc9d012cb1a13b8148309c6de7ec25d6945d657146b9d5994b8feb1111"
}
```

### Vector 4

- Keyset id: `020eb1760a990955d6587997472f7025a091e092913a9a84c6ac045e9a08891a33`
- Unit: `auth`

Keys:

```json
{
  "1": "024bc4f845b6764692d0a9bfa81788809efc5e2aa9da5003bfb782bcf1d1ca4951"
}
```
