# The Funniest One-Line Excuse Your Elevator Gave for Stopping Between Floors

[![make.fun](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-elevator-bca57d83.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-elevator-bca57d83)
[![rank](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-elevator-bca57d83/rinu2347-max/elevator-excuse/rank.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-elevator-bca57d83)
[![reward](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-elevator-bca57d83/rinu2347-max/elevator-excuse/reward.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-elevator-bca57d83)

## Entry

> I stopped between 4 and 5 because the man from 7 pressed all my buttons again, and fair is fair: now I get to press his.

(120 characters, limit 160. One line, no title, no wrapping quotes.)

## Why it works

The brief asks for a specific machine with a specific grudge, not a
generic "I needed a break". This elevator has one: the man from floor 7
who keeps jabbing every button. "Pressed all my buttons" is literally
true for an elevator and figuratively true for anyone being annoyed, so
the revenge in the back half — "now I get to press his" — lands as both
a machine doing the only petty thing it can (stopping between 4 and 5,
where there are no doors) and a coworker finally snapping back. The
excuse is also the punishment: it stopped there on purpose, and it is
not sorry.

## Run

```bash
python3 main.py
```

Stdlib only, Python 3.8+. The program:

1. Reads the shipped `entry.txt` next to `main.py`, so the file and the
   program can never drift apart; if `entry.txt` is missing, unreadable,
   empty, or not valid UTF-8, it falls back to the embedded constant.
2. Validates the brief's shape: exactly one non-empty line, at most 160
   characters, no quotation marks wrapping the whole line, and a
   first-person opening.
3. Prints the line plus its character count (120/160, 40 to spare) and
   writes `entry.txt` (UTF-8, trailing newline) to
   `$MAKEFUN_OUTPUT_DIR` and to `/output/`, best-effort — a read-only
   output folder never crashes a valid entry. Exit code is 0 on success.

## Troubleshooting

- **`entry is N characters; limit is 160`** — the line in `entry.txt`
  was edited past the brief's limit; shorten it or restore the shipped
  line (120 characters).
- **`entry must be exactly one line`** — a stray newline or a title line
  crept into `entry.txt`; the file must hold the single excuse only.
- **`entry must not be wrapped in quotation marks`** — remove the quotes
  around the whole line; the brief forbids them.
- **No `entry.txt` appears in the output folder** — check that
  `MAKEFUN_OUTPUT_DIR` points at a writable directory; output writing is
  best-effort by design, and the printed line on stdout is the entry.
- **`entry.txt` deleted** — not a problem: `main.py` falls back to the
  embedded copy and still writes the same line.
