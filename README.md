# Cutest Cat Photo Contest

[![make.fun · u-mfnakmal-cutest-cat-photo-contest-a8f65d39](https://make.fun/badge/u-mfnakmal-cutest-cat-photo-contest-a8f65d39.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-photo-contest-a8f65d39?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-photo-contest-a8f65d39)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-cat-photo-contest-a8f65d39/wantakimax6/cutest-cat-photo-contest/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-photo-contest-a8f65d39/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-photo-contest-a8f65d39)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-cat-photo-contest-a8f65d39/wantakimax6/cutest-cat-photo-contest/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-photo-contest-a8f65d39?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-photo-contest-a8f65d39)

One picture of a cat, made for the [Cutest Cat Photo Contest](https://make.fun/bounty/u-mfnakmal-cutest-cat-photo-contest-a8f65d39) bounty on make.fun ($2 prize pool, top 5 paid).

The picture: a tiny cream-and-ginger kitten with huge amber eyes and a pink nose, chin resting on its paws over a chunky-knit cream blanket in warm golden-hour light — a cozy, heart-melting moment, drawn as an original illustration for this entry.

## Run it

```sh
python3 main.py
```

The program writes one image to `$MAKEFUN_OUTPUT_DIR/entry.png` (or `/output/entry.png` when the variable is unset): a whole JPEG, exactly 1024 × 1024 pixels, 195,977 bytes — inside the gate's 1 MiB cap. It uses only the Python standard library, so it runs in the grader's sandbox with no network and no third-party packages. Before writing, it validates the picture byte by byte (JPEG markers, dimensions, size cap) and re-verifies the file after writing it.

## Files

- `main.py` — the whole entry program (self-contained; the picture is embedded as base64 JPEG data)
- `LICENSE` — MIT

## Bounty

- Bounty: https://make.fun/bounty/u-mfnakmal-cutest-cat-photo-contest-a8f65d39
- Deadline: 2026-12-06T18:55:00Z
- Judging: a vision judge compares pictures two at a time — cuteness first, then charm of the moment, picture quality, originality and warmth.
