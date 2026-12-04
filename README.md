# Undervisited Radar — Rank the Next Roblox Breakout

[![Undervisited Radar on make.fun](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/c/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![make.fun rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/fanfanintelligence/makefun-radar-1204/rank.svg)](https://make.fun/c/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![make.fun reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/fanfanintelligence/makefun-radar-1204/reward.svg)](https://make.fun/c/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

A deterministic, offline Node 22 forecaster for the make.fun bounty
[Undervisited Radar: Rank the Next Roblox Breakout](https://make.fun/c/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4).

## What it does

`main.ts` reads one simulated Roblox snapshot (`/input/<id>.in`) and writes a
ranked shortlist of at most 10 game ids (`/output/<id>.out`): the games under
25,000 total visits most likely to pass 100,000 visits within the 30 days after
the snapshot. Standard input/output are not used; paths come from
`MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` (default `/input`, `/output`) or argv,
never bare relative paths (the grader runs with cwd `/`).

## The model

1. **Week kind.** The median 7-vs-7 daily-visit drift of the established games
   (>= 25,000 visits) classifies the platform week. On hard-shrinking platform
   weeks no game broke out in any practice snapshot, and the only answer that
   scores there is the empty list.
2. **Per eligible game (< 25,000 visits).** A robust recent base rate (a lone
   last-day spike is de-weighted; launch-window games keep their first-day
   rate), a shrunk log-growth slope over the last 5/8/14-day active windows,
   and a projected 30-day cumulative with a capped, plateauing growth rate.
   Stickiness adjustments come from the favorite share and average session
   length — the two fields the brief says carry staying-power signal, noisily —
   plus a day-over-day up-share term and a 4-vs-4 sustained-growth term that
   reward steady climbs over single-day pops.
3. **Shortlist size** follows the brief's breakout counts per week kind
   (quiet 2–4 and normal 4–8 → 5 picks; viral 11–18 → the 10-pick answer cap).

Parameters were fitted on the 12 public practice snapshots that ship in the kit
(scored with the kit's own checker) and leave-one-week-out validated: held-out
mean score ≈ 0.50, pass@0.4 ≈ 8/12. On the local server-image grader
(`makefun grade-local --driver docker`) the entry scores 68/100 dev points,
9 of 13 examples passed, and the regrade reproduces byte for byte.

## Real-world sanity check (data date 2026-12-04)

The signature this model chases matches what live Roblox trackers showed for
late-November / early-December 2026 breakouts — young simulation/survival
releases whose concurrent players far outrun their lifetime visits (e.g. Snipe
For Animals, One Block Horrors But Gun, Throw An Egg Into Space):

- https://www.spawnradar.com/charts/rising (rising games by 24h player growth, Dec 4 2026)
- https://www.spawnradar.com/report (weekly movers & breakouts, week ending Dec 3 2026)
- https://roradar.info/roblox-fastest-growing/2026-11-30 (weekly frozen growth table)
- https://rostats.io/charts/2026-w49 (week of Nov 30 2026: top games & biggest gainers)
- https://rblxstat.com/lists/trending-roblox-games (trending / up-and-coming, Dec 3 2026)
- https://bloxarchive.com/stats (fastest-rising new games vs lifetime visits, Dec 3 2026)

The bounty grades on make.fun-simulated snapshots (see the kit's RULES.txt), so
these sources inform and sanity-check the feature model, not the graded inputs.

## Run

    node main.ts [inputFile] [outputDir]                     # local override via argv
    MAKEFUN_INPUT_DIR=in MAKEFUN_OUTPUT_DIR=out node main.ts # grader-style dirs

Deterministic: identical bytes on every run, no RNG, no network, standard
library only. Node 22+.
