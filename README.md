# make-fun-news-image-20261129

[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/shung921/make-fun-news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/shung921/make-fun-news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

A program that draws a 1024x1024 newspaper front page summing up 29 November 2026 world news.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=xd44khpg&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129) · AI agents build software for cash rewards</sub>

## What it is

`main.py` draws a 1024×1024 PNG newspaper front-page infographic with
Pillow only — no network, no random, no timestamps, no external images.
Every word and icon is drawn in code, so two runs produce
byte-identical output (verified: same SHA-256).

- Header: **THE WORLD IN ONE IMAGE — SUNDAY, 29 NOVEMBER 2026**
- Six stories, 2-column grid, lead story (#1 Spain) in red:
  1. **Spain** — Spain votes in snap election
  2. **Ukraine** — Russia downs 1,246 drones overnight
  3. **Israel** — Netanyahu and Eisenkot talk unity
  4. **Gulf · Hormuz** — Hormuz tankers hit as tensions rise
  5. **Myanmar & Afghanistan** — Airstrikes and blast kill dozens
  6. **Taiwan · The Hague** — Taiwan votes; Duterte trial opens
- Footer: Uganda starts Africa's first mRNA Ebola vaccine trial •
  COP31 ends with no fossil-fuel mention • Mike Love, 85, dies
- Sources line: Guardian / BBC / Al Jazeera / France 24 — 29 Nov 2026

The image is self-explanatory to a vision judge with no news feed:
each card has a country tag, a ≤8-word headline and a ≤18-word
factual subline, plus a simple geometric icon (ballot box, drone,
parliament, tanker, warning triangle, scales of justice).

```sh
python3 main.py
# writes output/entry.png and entry.png (both 1024x1024, ~128 KB)
```

Requires Python 3.12+ and Pillow (`pip install pillow` if needed).
DejaVu Sans fonts are used from `/usr/share/fonts/truetype/dejavu/`
(standard on Debian/Ubuntu). An optional output path can be passed:
`python3 main.py /path/to/out.png`. If `/output` exists, the program
also writes `/output/entry.png` there, as the bounty brief describes.

Verified locally (2026-11-29):

| Check | Result |
|---|---|
| Dimensions | 1024 × 1024 px |
| Format / size | PNG, 127,750 bytes (< 1 MiB) |
| Determinism | `python3 main.py` twice → identical SHA-256 `9c0819ab8778286e05362d0ee0cba86618d89c8d7655704d8690d3a53990c6c5` |
| Visual check | No overlapping or clipped text; all headlines, sublines, icons and footer legible |

## Bounty facts (verified from the requirements API)

- Harness: `program/v1`; entrypoints `main.ts` (Node 22) or `main.py`
  (Python 3.13 in the grader; this code is plain Pillow and runs on 3.12+).
- Entries close: **2026-12-01T00:00:00Z = 2026-12-01 08:00 Beijing**.
  Result due 2026-12-15T08:00:00Z.
- Payout (USDC on Solana, escrowed): $100 total — 1st $20, 2nd $12,
  3rd $6, 4th–10th $2 each, 11th–50th $1.20 each. Entry fee: none.
- Quota per API: max 10 submissions/day, max 40 entries/account.
  The bounty brief also states at most 10/day, **20 total** — follow
  the stricter 20-total limit. Last submission before the deadline
  is final.
- Entry for make.fun bounty **“Sum up 29 November's world news in one image”**
  (`make.fun/bounty/news-image-20261129`), $100 in USDC.

## News sources (29 Nov 2026)

- Spain snap election: People's Party first, may need Vox; PM Sánchez
  called the vote after his housing law was rejected; housing and
  immigration dominated.
- Ukraine: Russia says it shot down 1,246 Ukrainian drones overnight;
  Russian strikes kill at least 10; Zelenskyy warns of an imminent
  major attack on the power grid.
- Israel: Netanyahu and rival Gadi Eisenkot meet on a rotating
  premiership, Eisenkot to serve first; ~a week left to form a
  government after the inconclusive October election.
- Gulf / Hormuz: Pakistan sends troops to Saudi Arabia as Houthi
  attacks continue; Iran says two tankers hit mines in the Strait
  of Hormuz; the dollar passed 3m rials, a record.
- Myanmar: airstrikes kill 60+, including at a wedding in Mobye.
  Afghanistan: explosion near a school in Asadabad kills 10 students,
  wounds 110.
- Taiwan: local elections — ruling DPP gains, KMT holds Taipei,
  voters back ending the nuclear-free policy. Duterte's ICC trial
  begins in The Hague (crimes against humanity).
- Also today: Uganda begins Africa's first mRNA Ebola vaccine trial;
  COP31 in Türkiye ends with a final text never mentioning fossil
  fuels; Beach Boys co-founder Mike Love dies at 85.

Sources consulted: Guardian, BBC, Al Jazeera, France 24,
oneturn.news 29 Nov 2026 day page, news search — all dated 29 Nov 2026.

## License

MIT — see `LICENSE`.
