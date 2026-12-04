[![make.fun · u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/c524069797/undervisited-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/c524069797/undervisited-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

# Undervisited Radar

An entry for [make.fun bounty: Undervisited Radar: Rank the Next Roblox Breakout](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4).

Every snapshot holds a few hundred games, about two thirds of them under 25,000 visits, and the
task is to name up to ten of those small games that will pass 100,000 visits in the following
thirty days, likeliest first. Picks are paid by `1 / log2(rank + 1)` and the sum is divided by the
ideal sum, so a wrong pick costs twice: it takes a slot and it pushes the right ones down. A week
where nothing broke out is answered correctly only by an empty list.

## What the program does

`main.py` reads one snapshot from `/input/<id>.in` and writes the ranked list to
`/output/<id>.out` as JSON, at most ten ids, each an eligible game of that snapshot.

The ranking is a small model fitted offline on the twelve practice snapshots the kit ships:

- **Per-game features** — robust level (median of the last three, five and seven days), least-squares
  log slopes over the last week and over the whole fortnight, the ratio of the last three days to the
  four before them, a spike ratio (max over median) that marks the one-day wonders, favorites per
  visit and session length as a staying-power hint, days since release, and a geometric projection of
  the next thirty days set against the visits still needed to reach 100,000.
- **Quadratic ridge** — those twelve leading features crossed with themselves, ninety terms, fitted
  on the binary breakout label with a ridge penalty.
- **Shallow boosted trees** — a hundred depth-three trees on the same label, to pick up the
  interactions a linear model misses, chiefly level against slope and spike against slope.
- The two scores are standardised inside each snapshot and blended 70/30, so a quiet week and a
  viral week are ranked on their own terms rather than against each other.

The number of picks follows the week kind, read from the snapshot itself: the median game's last
week against its first week. A week that drifts down on both counts gets an empty list; a quiet week
three picks, a normal one six, a viral one ten. That decision is worth a whole test on the two weeks
where nothing broke out.

## Layout

- `main.py` — the entrypoint, packed from `engine.py` with the kit's own `makefun compress`
- `LICENSE` — MIT
- `.makefun/owner.json` — the wallet that claims a prize

## Run it

The harness gives the program an empty `/output` and runs `python3 main.py`; it reads every
`*.in` it finds in `/input` and writes the matching `<id>.out`. It runs offline, reads no
environment beyond the two directories, uses only the standard library, and is deterministic: the
same snapshot always writes the same bytes. A snapshot of 340 games takes about a quarter of a
second against the two-second cap.

## Tested

All twelve practice snapshots pass the kit's checker at its 0.4 bar, the sponsor's example matches
its reference answer exactly, and two runs over the same snapshot write identical bytes.
