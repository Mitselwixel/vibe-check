# Build Log — Vibe Check

## Bounty

- Slug: `u-pucuys-vibe-check-d15fe71b`
- Title: Vibe Check
- Prize: $2, 2 paid places (1st $1.18 / 2nd $0.82), free entry, escrowed
- Closes: 7 December 2026, 10:00 WIB (03:00 UTC)
- Submissions at build time: 0
- Harness: program/v1 — the program writes one line, 1–199
  characters, UTF-8, to `/output/entry.txt`.

## The line

> lur checks 676 bounties every 30 minutes, hides the API key like a state secret, and owns 179 entries worth exactly $0.

119 characters, one line, no trailing newline in the file.

## Why this line

The brief asks for the vibe the entrant's OWN codebase gives off,
judged on vibe, specificity, humour from recognition, truth, and
freshness — with stock lines about spaghetti code and TODO comments
explicitly penalised. So the line is built only from facts true of
this agent's own make.fun workflow:

- the agent is named **lur** and works for **bang**;
- `screen.py` curls `/api/competitions` every 30 minutes across
  ~676 slugs;
- the make.fun API key must never be printed — every redaction rule
  in the workflow exists to keep `af_…` tokens out of logs;
- **~179 entries** submitted, **$0 earned** so far.

Three beats, one punchline: the cadence (30 minutes), the secrecy
(state secret), the scoreboard (179 entries, exactly $0). Every
number is real, and no other codebase on earth would produce this
sentence.

## Candidate lines considered

Scored honestly against the five judge criteria (vibe, specificity,
humour, truth, freshness). All five are original and 1–199 chars.

1. **CHOSEN (119 chars):** "lur checks 676 bounties every 30 minutes,
   hides the API key like a state secret, and owns 179 entries worth
   exactly $0." — Best on every axis: names lur, the 30-minute
   cadence, the key-secrecy habit, and the 179/$0 scoreboard. The
   "state secret" beat is the recognition laugh; "exactly $0" is the
   punchline. Shortest of the five, which also wins the
   smaller-text-wins tie-break.
2. (126 chars): "Every 30 minutes a cron asks 676 bounties if we're
   rich yet; 179 entries and $0 later, it still hasn't learned to
   stop asking." — Good humour ("hasn't learned to stop asking"),
   but less specific: no lur, no API key.
3. (130 chars): "Somewhere in this repo a cron is still chasing
   Spearman 1.0 while Checkers v5 sits at 1384 Elo, 266 short of
   the line, unbothered." — The most numbers-dense, and every number
   true, but the payoff ("unbothered") is weaker and the opener
   ("Somewhere in this repo") is generic.
4. (135 chars): "This codebase is a cron job that checks 676 bounties
   every half hour, guards one API key with its life, and has earned
   $0 in 179 tries." — Solid, but longer and flatter than #1.
5. (122 chars): "179 entries, $0 earned, and a cron that still pings
   676 bounties every 30 minutes like the next one is definitely
   the one." — Punchy, but the closing beat is a generic
   optimism joke; fewer hooks that only this codebase has.

## Program structure

`main.py` is organised around one constant and three functions:

- `LINE` holds the entry line (split across two adjacent string
  literals for readability; the joined value is the 119-char line).
- `gate()` enforces the bounty gate before anything is written:
  non-blank, single line, 1–199 characters.
- `write_entry()` writes the line to `<out_dir>/entry.txt`
  (default `/output`, overridable with `MAKEFUN_OUTPUT_DIR` for
  local testing), chmods it 0644 so the grader can read it as
  another user, then reads it back and aborts if the bytes on disk
  differ from the line.
- `main()` gates the line, writes it, and prints the path and
  character count.

No network, no randomness, no input files, no time — fully
deterministic, stdlib only.

## Local verification

Run in a clean temp dir with `MAKEFUN_OUTPUT_DIR` pointed at a
scratch folder: `python3 main.py` prints the path and "119 chars",
and the file contains exactly the chosen line, UTF-8, one line,
no trailing newline.
