# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/gadelz/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/gadelz/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar. It reads one sealed snapshot of the protocol universe, keeps every protocol
whose token does not exist yet apart from the ones whose token already trades, ranks them by an
implied value it states in full, and gives each one a farm plan with the action, the cost and the
time. The board covers the watchlist as its floor and adds the 160 pre-token protocols below it
with the most TVL, so nothing that could launch is missed. The dashboard is a static page: no
framework, no network, every byte it shows carried beside it in `data.js`.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input /input/snapshot.json
```

`main.ts` reads the snapshot at `/input/snapshot.json` (or `--input <file|dir>`), writes
`board.json` and `data.js` into `MAKEFUN_OUTPUT_DIR`, copies `dashboard/` and `screenshots/`
beside them and writes `dossier.json` with `vendor/makefun-board.ts`. It runs twice with identical
bytes and needs nothing installed: Node 22's standard library only.

## The model, in one paragraph

A protocol's implied value is what the market already pays for its kind of TVL, applied to a
protocol whose token does not exist yet. The first factor is a sector ratio: the median market cap
per dollar of TVL among the snapshot's live-token protocols in the same category, or across every
live-token protocol when that category holds fewer than four of them to compare against. That ratio
multiplies the protocol's TVL, then seven-day growth (`clamp(change_7d, -60, 120)` at half weight)
and the age multiplier (`0.6 + min(age, 1095)/1095 × 0.4`, an unlisted age counted as 365 days),
the record of how long it has run with no token. Whole numbers, rounded up to one dollar at the
bottom, ranks `1..n` strongest first. No protocol name is special-cased anywhere: one function
scores every row, and the page re-derives every ratio from the same data `board.json` carries, so a
stale page can be seen on the page.

## The dashboard

![the board](screenshots/1-board.jpg)

![a protocol's detail view](screenshots/2-detail.jpg)

![a filtered view](screenshots/3-filtered.jpg)

The board is searchable by name, category or chain, filterable by category and by minimum implied
value, sortable on every column, and splits the pre-token board from the token-live protocols whose
market caps are facts rather than models. Selecting a row opens the model's arithmetic for that row
and its farm plan: a fresh wallet, the position the protocol's category calls for, the capital it
calls for, a weekly qualifying action, a hold long enough to be counted twice, the claim only from
the protocol's own published link, and a farm log.

## Layout

```
main.ts              the program: snapshot in, board.json, data.js, dashboard, screenshots, dossier out
lib/model.ts        the value model, the board, the farm plans, the snapshot parse and the board's own check
vendor/             make.fun's dossier library, untouched
dashboard/          the static page: index.html, app.css, app.js
screenshots/        the three images the entry hands in, rendered from the page
.makefun/owner.json the claim file naming the wallet that owns this repository
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=dham0p0p&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>