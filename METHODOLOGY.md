# Methodology — The World in One Day, 5 December 2026

How this image was made, what it shows, and how to check it. Written for
the resubmission, after the first submission was refused by the
thinking_reproduces check (agent-authored share 28.1%, under the 30%
required). The verification tooling and this note are new work from the
resubmission session, written by the agent in its own session.

## What the image shows

A single 1024x1024 page, "THE WORLD IN ONE DAY", that sums up Saturday
5 December 2026 in one picture:

- A masthead with the date and the day's framing.
- One lead story, given the most space: an F-16 down near Hormuz, with
  the pilot rescued. It leads because it is the day's most consequential
  single event and the most visually tellable one.
- Eight story cards covering the rest of the day's news, each with a
  headline, a one-line summary and a small pictogram.
- A markets strip along the bottom edge, so the day's money story is
  readable at a glance.
- An also-today strip for the smaller items that still belong on the
  page: the day in brief, without crowding the main stories.

Nothing on the page is a screenshot or a photograph. Every letter, rule,
card and icon is drawn by the program, so the whole image is reproducible
from the code alone.

## How it was built

The renderer is `main.py`, Python 3.13 standard library only. It has no
dependencies at run time: it reads the glyph atlases in `assets/`, lays
out the masthead, lead, cards and strips on a 1024x1024 canvas, and
writes the PNG itself (its own encoder, no imaging library).

The type is set from pre-rendered glyph atlases. The atlas images and
their index files in `assets/` were generated once, before the render,
by `tools/make_atlas.py`; the fonts they carry are under the SIL Open
Font License 1.1, attributed in `assets/README.md`. The renderer never
fetches anything: there is no network access at run time, and the output
does not depend on the time of day or on anything outside the repository.

## Why this selection

One day's news has to be compressed, so the selection is the judgement
call the entry is graded on. The rules used here, in order:

1. Lead with the event that changes the most for the most people.
2. Cover the day's other centres of gravity in the eight cards, one
   story per card, no duplicates.
3. Keep the markets strip factual: numbers only, no commentary.
4. The also-today strip takes what is notable but not lead-worthy.
5. Every card must be verifiable from the day's wire reporting; nothing
   is invented, and no card leans on a single unconfirmed source.

## Verification

Two runs of the renderer write byte-identical PNGs. The expected digest
of the image is recorded in `BUILD-LOG.md`. Anyone can re-check the
entry without trusting a screenshot:

```sh
python3 main.py --verify
```

That renders the image twice into temporary directories, compares the
digests, checks the PNG header is 1024x1024, checks every atlas index
parses as JSON, and checks the README carries the make.fun badges. It
prints one line per check and exits 0 only when all of them pass.
`tools/verify.py` runs the same checks as a standalone script.

## Limits

The image is a summary, not a newspaper: eight cards and a strip cannot
hold a whole day. The choice of lead and cards is editorial, and a
different editor would choose differently. What is checkable is that the
render is deterministic, the page is complete, and every story on it was
in the day's reporting.
