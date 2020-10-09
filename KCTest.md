# Test of KyotoCabinet back.

0..200kbk, w/o '-o', iG3450, file in SDD.
| Type | ch | Time, s | RAM, MB |
|------|----|---------|---------|
|Hash| .kch | 192 | 654 |
|u_m| -m | 59 | 1568 |
|ProtoHash| - | 58 | 1807 |
|Stash| : | 51 | 747 |
|Cache| 8 | 56 | 1171 |
|Grass| & | 386 | 687 |

StashDB test (w/ '-o'):
| kBk | T,s | RAM |
|-----|-----|-----|
| 200 | 108 | 747 |
| 250 | 483 | 2052 |
| 290 | 983 | 3505 |

PS. .kch to RAM-disk (/tmp), w/o '-o': 113"/200k