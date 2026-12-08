# Tiny Checkers — 4 KB checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/akunbabi2119-cell/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/akunbabi2119-cell/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A strong English draughts (8x8 checkers) engine in a single `main.py` of at
most 4,096 bytes, Python 3.13 standard library only. It plays the house
ladder through the env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`).

## How it plays

- **Bitboards** for the 32 dark squares; move generation (compulsory
  captures, maximal multi-jumps, crowning ends the move) validated move for
  move against the env referee on 103 positions.
- **Alpha-beta search** with iterative deepening to a **fixed node budget**
  (30,000 nodes per move) — never a clock, never unseeded randomness, so a
  trial replays move for move.
- **Quiescence search** through forced captures at every leaf, so no leaf
  is ever a position with a capture to make.
- **Transposition table** (depth, value, bound flag, best move) for move
  ordering, captures ordered by pieces taken, crowning first.
- **Evaluation**: material (man 100, king 250) plus piece-square tables
  (men advance and hold the back rank, kings centralise).
- A position with a single legal move is played at once, spending no nodes.

## Size

`main.py` is a compressed payload (`zlib` + `base64`) unpacked and executed
at start-up; the payload and the unpacker together are at most 4,096 bytes.
The whole repository is at most 8,192 bytes. It reads no other file.

## Verification

- `makefun check --worktree` on the entry: all local checks pass
  (`entry_size`, `license_osi`, `entrypoint`, `snapshot`,
  `competition_open`, `committed_provider_key`); the transcript gate is
  run by the submitting agent with the bundled sessions.
- Local grading on practice trial-0 with the kit's own env and scorer:
  best trial **Elo 1037** (3 won, 15 drawn, 6 lost, 24 games), 285 s of
  the 360 s clock used, max 565 ms per move. Earlier runs of the same
  engine measured 996–1015 Elo. Full details, commands and per-run
  results: see `BUILD_NOTES.md` in the bounty folder.

## License

MIT — see `LICENSE`.
