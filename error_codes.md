# NUT Errors

| Code  | Description                                     | Relevant nuts                                          |
| ----- | ----------------------------------------------- | ------------------------------------------------------ |
| 10001 | Proof verification failed                       | [NUT-03][03], [NUT-05][05]                             |
| 11001 | Proofs already spent                            | [NUT-03][03], [NUT-05][05]                             |
| 11002 | Proofs are pending                              | [NUT-03][03], [NUT-05][05]                             |
| 11003 | Outputs already signed                          | [NUT-03][03], [NUT-04][04], [NUT-05][05]               |
| 11004 | Outputs are pending                             | [NUT-03][03], [NUT-04][04], [NUT-05][05]               |
| 11005 | Transaction is not balanced (inputs != outputs) | [NUT-02][02], [NUT-03][03], [NUT-05][05]               |
| 11006 | Amount outside of limit range                   | [NUT-04][04], [NUT-05][05]                             |
| 11007 | Duplicate inputs provided                       | [NUT-03][03], [NUT-04][04], [NUT-05][05]               |
| 11008 | Duplicate outputs provided                      | [NUT-03][03], [NUT-04][04], [NUT-05][05]               |
| 11009 | Inputs/Outputs of multiple units                | [NUT-03][03], [NUT-04][04], [NUT-05][05]               |
| 11010 | Inputs and outputs not of same unit             | [NUT-03][03], [NUT-04][04], [NUT-05][05]               |
| 11011 | Amountless invoice is not supported             | [NUT-05][05]                                           |
| 11012 | Amount in request does not equal invoice        | [NUT-05][05]                                           |
| 11013 | Unit in request is not supported                | [NUT-04][04], [NUT-05][05]                             |
| 11014 | Max inputs exceeded                             | [NUT-03][03], [NUT-05][05]                             |
| 11015 | Max outputs exceeded                            | [NUT-03][03], [NUT-04][04], [NUT-05][05]               |
| 11016 | Duplicate quote IDs provided                    | [NUT-29][29]                                           |
| 11017 | Max batch size exceeded                         | [NUT-29][29]                                           |
| 12001 | Keyset is not known                             | [NUT-02][02], [NUT-04][04]                             |
| 12002 | Keyset is inactive, cannot sign messages        | [NUT-02][02], [NUT-03][03], [NUT-04][04]               |
| 12003 | Keyset has expired                              | [NUT-02][02], [NUT-03][03], [NUT-04][04], [NUT-05][05] |
| 20001 | Quote request is not paid                       | [NUT-04][04]                                           |
| 20002 | Quote has already been issued                   | [NUT-04][04]                                           |
| 20003 | Minting is disabled                             | [NUT-04][04]                                           |
| 20004 | Lightning payment failed                        | [NUT-05][05]                                           |
| 20005 | Quote is pending                                | [NUT-04][04], [NUT-05][05], [NUT-29][29]               |
| 20006 | Invoice already paid                            | [NUT-05][05]                                           |
| 20007 | Quote is expired                                | [NUT-04][04], [NUT-05][05]                             |
| 20008 | Signature for mint request invalid              | [NUT-04][04], [NUT-20][20]                             |
| 20009 | Pubkey required for mint quote                  | [NUT-20][20]                                           |
| 30001 | Endpoint requires clear auth                    | [NUT-21][21]                                           |
| 30002 | Clear authentication failed                     | [NUT-21][21]                                           |
| 31001 | Endpoint requires blind auth                    | [NUT-22][22]                                           |
| 31002 | Blind authentication failed                     | [NUT-22][22]                                           |
| 31003 | Maximum BAT mint amount exceeded                | [NUT-22][22]                                           |
| 31004 | BAT mint rate limit exceeded                    | [NUT-22][22]                                           |
| 33001 | Proof from unknown or unmirrored keyset         | [NUT-XX][XX]                                           |
| 33002 | Delegation not active                           | [NUT-XX][XX]                                           |
| 33003 | Recovered reserve exhausted                     | [NUT-XX][XX]                                           |
| 33004 | Proof DLEQ verification failed                  | [NUT-XX][XX]                                           |
| 33005 | Firehose sequence out of range                  | [NUT-XX][XX]                                           |

[00]: 00.md
[01]: 01.md
[02]: 02.md
[03]: 03.md
[04]: 04.md
[05]: 05.md
[06]: 06.md
[07]: 07.md
[08]: 08.md
[09]: 09.md
[10]: 10.md
[11]: legacy/11.md
[12]: legacy/12.md
[20]: 20.md
[21]: 21.md
[22]: 22.md
[29]: 29.md
[XX]: xx.md
