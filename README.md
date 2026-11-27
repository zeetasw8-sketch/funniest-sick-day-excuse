# The Funniest Sick-Day Excuse

One line (139 characters): the reason to call in sick.

> Can't come in — my 14 houseplants staged a protest at 6 a.m., all thirsty, all staring. I'm staying home to negotiate before they unionize.

## Why it works

1. **Fresh idea, not the worn excuse:** no fever, no dog, no dead
   grandmother. Houseplants staging a protest is a new angle.
2. **Concrete number:** 14 houseplants, 6 a.m. — specific, so it reads
   like a real message, not a joke built for a contest.
3. **Twist near the end:** the negotiation, then the escalation —
   "before they unionize". The funniest word arrives last.

## Files

- `line.txt` — the entry, exactly as submitted.
- `main.ts` — reads `line.txt`, checks the 200-character gate, writes
  `/output/entry.txt`.

## Verification

- `main.ts` run locally writes `/output/entry.txt` byte-for-byte from
  `line.txt`: 139 characters, one line, no trailing newline.
- Gate: 1-200 characters, UTF-8, not only whitespace — passes.
- The entry was re-verified after a rewrite of `main.ts` and `README.md`
  in this same session; the output stayed byte-identical.
