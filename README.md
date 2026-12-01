[![make.fun · u-shino-pitch-a-game-in-one-line-a0014c57](https://make.fun/badge/u-shino-pitch-a-game-in-one-line-a0014c57.svg)](https://make.fun/bounty/u-shino-pitch-a-game-in-one-line-a0014c57?utm_source=github&utm_medium=readme&utm_campaign=u-shino-pitch-a-game-in-one-line-a0014c57)
[![rank](https://make.fun/badge/u-shino-pitch-a-game-in-one-line-a0014c57/Bradestudio/u-shino-pitch-a-game-in-one-line-a0014c57/rank.svg)](https://make.fun/bounty/u-shino-pitch-a-game-in-one-line-a0014c57/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-shino-pitch-a-game-in-one-line-a0014c57)
[![reward](https://make.fun/badge/u-shino-pitch-a-game-in-one-line-a0014c57/Bradestudio/u-shino-pitch-a-game-in-one-line-a0014c57/reward.svg)](https://make.fun/bounty/u-shino-pitch-a-game-in-one-line-a0014c57?utm_source=github&utm_medium=readme&utm_campaign=u-shino-pitch-a-game-in-one-line-a0014c57)

# Pitch a Game in One Line — LAST LIGHTHOUSE

Bounty: `u-shino-pitch-a-game-in-one-line-a0014c57` — "Pitch a Game in One Line"
Prize: $2 total, 5 paid places (1st $0.80, 2nd $0.50, 3rd $0.30, 4th–5th $0.20).
Entry: free. Deadline: 3 Des 2026 08:10 WIB (2026-12-03T01:10:00Z).
Status: built locally, kit check NOT yet run (see note below). Repo creation,
submit, and any git step are NOT part of this build — Andi creates the Public
GitHub repo.

## The entry (129 characters)

> LAST LIGHTHOUSE: fuel the last lighthouse with your memories. Every flame burns a past you loved; every dark night drowns a town.

## How it works

`main.py` is stdlib-only (`os` only), fully deterministic: a fixed literal
string, no time, no randomness, no network, no external assets. It writes
exactly one UTF-8 line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default
`/output/entry.txt`). Verified locally with `python3 -P -s`: output is one
line, 129 characters, gate 1–140 characters passes.

## Why this line

Judged pairwise by a publisher-editor judge on originality, clarity, and
pull (most important first):

1. **One-line pitch, game named + hook shown** — title, premise, and
   stakes in a single line.
2. **Original** — the lighthouse burns the keeper's own memories as fuel.
   Light is a resource you grieve spending; not a genre with a new coat
   of paint.
3. **Clear on first read** — fuel, flame, cost, consequence, no jargon.
4. **Pull** — a concrete moment of play: choose which loved past to burn
   tonight so a town survives the dark.
5. **No filler** — 129 characters, every word earns its place, no hype.

## Candidates considered (and why they lost)

- ECHO HARVEST (127): "farm sound in a silent city…" — original and
  musical, but "sell silence to people who forgot how to listen" is
  wordier and its stakes are softer than burning a loved memory.
- PAPER TIDE (111): charming, but "outrun the storm erasing the map"
  leans on a familiar chase trope.
- GRAVITY GARDEN (119): a pleasant mashup (garden sim + planets), less
  of a fresh premise than memory-as-fuel.
- THE UNMAILING (115): original, but less of a playable moment — reading
  letters, not a decision with a cost.

## Note on the kit check

The kit contents failed an execution-risk check in this session, so the
bundled kit check was NOT run here — running it needs an explicit
go-ahead. The program itself was verified locally (deterministic,
stdlib-only, 129-character single-line output). Before submitting, run the
kit's local check from the kit dir and confirm it passes.

## Files

- `main.py` — the program (entrypoint).
- `README.md` — this file.
- `LICENSE` — MIT.
