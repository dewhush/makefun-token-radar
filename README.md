[![make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/dewhush/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/dewhush/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

Entry for the make.fun bounty: https://make.fun/bounty/token-radar-01

# Token Radar (radar-2)

A token launch radar: it reads the sealed DefiLlama snapshot, finds every
pre-token protocol (the 40-protocol watchlist plus early protocols below the
floor, by TVL and by growth), ranks them by an implied value calibrated from
the live market in the same snapshot, and gives each one a concrete farm plan
with costs and times. The dashboard is a static page with no network: board,
spotlight cards, category / chain / band filters, a model sandbox that
reprices the board live, and a detail view per protocol.

Run locally:

    mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json

then serve `out/` with any static server and open `dashboard/index.html`.
