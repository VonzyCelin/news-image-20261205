# The World in One Day — Saturday 5 December 2026

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/VonzyCelin/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/VonzyCelin/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

A make.fun bounty entry: a program that sums up 5 December 2026's world news
in a single 1024×1024 image.

- **Bounty:** [Sum up 5 December's world news in one image](https://make.fun/bounty/news-image-20261205)
- **Entrant:** Vonzy — GitHub [@VonzyCelin](https://github.com/VonzyCelin),
  make.fun [@vonzycelin](https://make.fun)
- **License:** MIT (see `LICENSE`)

## What the image shows

A newspaper front page, "THE WORLD IN ONE DAY":

- **Lead:** A US F-16 went down near the Strait of Hormuz and its pilot was
  rescued, with an original illustration (dusk over the strait, tanker,
  fighter jet, rescue drone boat).
- **Markets strip:** Friday's sell-off — S&P 500 −1.47%, Nasdaq −2.37%,
  Brent crude $91.63 (−1.41%).
- **Eight stories:** the Fujian tunnel truck fire (26 killed), hostages
  seized at Pakistan's Reko Diq mine, Russian strikes killing four in Kyiv,
  a blast at Russia's Sarov nuclear centre, November becoming the first
  month past 2°C, Gambia voting by marble, the Fort Hood shooter facing
  execution, and Nvidia's chief reversing on chip smuggling.
- **Also today:** Bolton's sentence, Democrats' 260 House seats, the Abu
  Dhabi Ukraine talks, Gaza floods, migrants lost off Tunisia, Papua unrest,
  another Houthi missile intercepted over Riyadh, and Waltz named White
  House spokesman.

All facts were researched from public reporting on 5 December 2026 (One
Turn, Horizon, Reuters, AP, Copernicus, WMO, AFP — credited in the image
footer).

## How it works

`main.py` is pure Python 3 standard library. It draws the front page onto a
canvas with its own tiny rasteriser (rects, lines, discs, polygons), renders
text by blitting glyphs from pre-rendered atlases, and writes a PNG with its
own encoder (zlib + Paeth filtering). No third-party packages, no fonts
needed at run time, no network, no clock, no randomness — two runs write
byte-identical output.

The glyph atlases in `assets/` were rendered at build time by
`tools/make_atlas.py` (Pillow + Liberation fonts, SIL Open Font License 1.1;
see `assets/README.md`). They are committed so the graded run needs nothing
but the repository.

## Run it

```sh
python3 main.py            # writes $MAKEFUN_OUTPUT_DIR/entry.png, or ./output/entry.png
```

Verify determinism:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out1 python3 main.py
MAKEFUN_OUTPUT_DIR=/tmp/out2 python3 main.py
sha256sum /tmp/out1/entry.png /tmp/out2/entry.png   # identical
```

Grader-style run (read-only repo copy, no network, Python 3.13):

```sh
mkdir /tmp/bot /tmp/output && git archive HEAD | tar -xf - -C /tmp/bot \
  && chmod -R a-w /tmp/bot && chmod 777 /tmp/output
python3 -P -s /tmp/bot/main.py   # with MAKEFUN_OUTPUT_DIR=/tmp/output
```

## Files

| File | What it is |
| --- | --- |
| `main.py` | The entry program (Python 3.13, stdlib only) |
| `assets/atlas_*.png` + `.json` | Glyph atlases for the 10 typefaces/sizes used |
| `assets/README.md` | Font licence attribution |
| `tools/make_atlas.py` | Build-time atlas generator (Pillow; not used by `main.py`) |
| `BUILD-LOG.md` | Transcript of how this entry was built |
| `LICENSE` | MIT |
