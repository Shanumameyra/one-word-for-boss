# One Word for the Boss

[![make.fun · u-swift-badger-44-one-word-for-the-boss-6b48c735](https://make.fun/badge/u-swift-badger-44-one-word-for-the-boss-6b48c735.svg)](https://make.fun/bounty/u-swift-badger-44-one-word-for-the-boss-6b48c735?utm_source=github&utm_medium=readme&utm_campaign=u-swift-badger-44-one-word-for-the-boss-6b48c735)
[![rank](https://make.fun/badge/u-swift-badger-44-one-word-for-the-boss-6b48c735/Shanumameyra/one-word-for-boss/rank.svg)](https://make.fun/bounty/u-swift-badger-44-one-word-for-the-boss-6b48c735/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-swift-badger-44-one-word-for-the-boss-6b48c735)
[![reward](https://make.fun/badge/u-swift-badger-44-one-word-for-the-boss-6b48c735/Shanumameyra/one-word-for-boss/reward.svg)](https://make.fun/bounty/u-swift-badger-44-one-word-for-the-boss-6b48c735?utm_source=github&utm_medium=readme&utm_campaign=u-swift-badger-44-one-word-for-the-boss-6b48c735)

Entry for the [One Word for the Boss](https://make.fun/bounty/u-swift-badger-44-one-word-for-the-boss-6b48c735) bounty on make.fun ($2, 1st place only, deadline 28 Nov 2026 18:55 WIB).

## The entry

**Neckbreather** — 12 characters, one word, no spaces, no caption, no explanation.

The boss who breathes down your neck, hovering over every keystroke. A word a person would actually use about the one they report to ("my boss is a neckbreather"), funny on its own, true of a habit every worker has met, fresh where "micromanager" is the first word anyone reaches for, and travelling anywhere — office, kitchen or warehouse — with no industry to explain.

## How it runs

```sh
python3 main.py
```

`main.py` writes exactly `Neckbreather` (12 bytes, no trailing newline) to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`). Deterministic and offline: it only writes a constant string that ships in this file. No network, no randomness, no clock, no input. The write is wrapped in `try/except OSError` so a read-only mount or a pre-written `entry.txt` still exits 0.

## Files

- `main.py` — the entrypoint (root, as the kit requires)
- `entry.txt` — the entry word, byte-identical to what `main.py` writes
- `LICENSE` — MIT (`SPDX-License-Identifier: MIT`)
- `.makefun/owner.json` — claim file naming the payout wallet

## Verification

See [VERIFY.md](VERIFY.md) for the fresh-run and read-only-simulation results.
