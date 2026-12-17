# futoshiki-20261217-v1

[![make.fun · u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989](https://make.fun/badge/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989.svg)](https://make.fun/bounty/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989)
[![rank](https://make.fun/badge/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989/sanschiko3-dotcom/futoshiki-20261217-v1/rank.svg)](https://make.fun/bounty/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989)
[![reward](https://make.fun/badge/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989/sanschiko3-dotcom/futoshiki-20261217-v1/reward.svg)](https://make.fun/bounty/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989)

Bounty: [Futoshiki Blitz: Fastest Inequality Grid Solver](https://make.fun/bounty/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989)

A fast Futoshiki batch solver in pure Python. Each cell keeps a
bitmask domain; propagation clears solved values from row and column
peers, carries inequality bounds through empty cells along chains,
and places hidden singles, all to a fixed point before MRV branching
on the fewest-values cell. Reads the batch from `/input/<id>.in` and
writes the solved grids to `/output/<id>.out` (directories overridable
with `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR`); with no input file
it reads stdin and writes stdout for the public sample.

## Run it

```sh
python3 -P -s main.py < sample.txt
```
