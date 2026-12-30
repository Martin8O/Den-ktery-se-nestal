# Den, který se nestal

**A finished Czech science-fiction novel.**

This repository holds a complete 53,000-word original novel written natively in Czech, together
with the worldbuilding bible it was written against, the foreshadowing ledger that binds every
setup to its payoff, the one-command quality gate it has to pass, and the build pipeline that turns
the manuscript into an EPUB, a MOBI and a 178-page A5 PDF.

The prose and the story bible are Czech; the code is English.

> ### ⚠️ Spoilers
> `bible/` is the story's design document. `plot-architecture.md`, `foreshadowing-ledger.md` and
> `invented-canon.md` contain **every twist, in full, with its mechanism**. If you intend to read
> the book, read `manuscript/` (or a built file) and stay out of `bible/`.

## 📖 Stáhnout knihu · Download the book

| Formát | Soubor |
|---|---|
| **EPUB** (čtečky, telefon) | [den-ktery-se-nestal.epub](https://github.com/Martin8O/den-ktery-se-nestal/releases/download/v1.0/den-ktery-se-nestal.epub) |
| **PDF** (A5, k tisku / na počítač) | [den-ktery-se-nestal.pdf](https://github.com/Martin8O/den-ktery-se-nestal/releases/download/v1.0/den-ktery-se-nestal.pdf) |
| **MOBI** (starší Kindle) | [den-ktery-se-nestal.mobi](https://github.com/Martin8O/den-ktery-se-nestal/releases/download/v1.0/den-ktery-se-nestal.mobi) |

Pro novější Kindle stačí poslat EPUB přes *Send to Kindle* — Amazon ho převede sám.
Všechny soubory najdete i na stránce [vydání v1.0](https://github.com/Martin8O/den-ktery-se-nestal/releases/tag/v1.0).

---

## The book

A verifier at the Institute of Retrospection measures what the past can prove. Her job rests on a
single doctrine: *one person's memory weighs nothing*. Then a case crosses her desk in which the
only thing that disagrees with the record is a memory of her own.

Bureaucratic SF: no time travel, no aliens, no chosen one. The horror is administrative and the
tenderness is earned. Rated 18+ — violence is brief, consequential and never sexual; the worst
things in the book happen inside forms.

| | |
|---|---|
| **Length** | 53,470 words · 178 pages (A5) |
| **Shape** | 3 parts × 7 units = 15 chapters + 6 first-person interludes |
| **Chapter band** | 2,800–4,200 words hard, 3,200–3,800 target — every unit inside it |
| **POV** | Close third, past tense, one head; interludes are first person, present tense |
| **Twists** | 5, tracked across 14 plant → payoff rows, all paid |
| **Formats** | EPUB · MOBI · A5 PDF, built by one command |

**Written with AI.** The text was written with Claude, under the author's direction.

## Repo layout

```
bible/          the single source of truth  (SPOILERS)
  world-rules.md          the invented mechanics
  characters.md           want / wound / lie / arc per character
  plot-architecture.md    parts → sequences → chapters, theme, twist dossiers
  chapter-grid.md         21 cards: goal · friction · turn · out-hook · beats · plants
  style-guide.md          voice + language rules; §8 is the gate's config
  foreshadowing-ledger.md every plant bound to its payoff
  invented-canon.md       log of the invented facts
  timeline.md  glossary.md

manuscript/part-N/        the prose; YAML front-matter mirrors the grid
tools/gate.py             the quality gate (standard library only)
tools/build.ps1           EPUB + MOBI + A5 PDF
tools/make_cover.py       the cover, generated (Pillow, seeded, reproducible)
book/                     front matter, colophon, metadata, cover
```

## The quality gate

```bash
python tools/gate.py            # full run over manuscript/ against bible/
python tools/gate.py --cards    # audit the chapter grid itself
python tools/gate.py --selftest # prove every check fires on seeded bad input
python tools/gate.py --assemble out.md
```

Seventeen checks, standard library only, no dependencies. Among them:

- **Front-matter schema** — nine keys, right order, right types, on every file.
- **Card mirror** — title, date and the `plants:`/`payoffs:` lists must match the grid exactly.
  The grid is the contract; prose that drifts from its card fails.
- **Word bands** — hard bands fail, target bands warn.
- **Banned phrases and calques** — hard failures. Clichés and translationese from English.
- **Register lists** — filter verbs, said-bookisms, epithets, overused adverbs, simile density:
  report-only.
- **Ledger cross-check** — plants and payoffs reconciled in both directions.
- **Timeline** — front-matter dates against `timeline.md`; the POV thread must be strictly
  increasing; book order monotonic.
- **Glossary** — a repeated capitalised term must exist in the glossary, with a
  declension-tolerant lookup so Czech inflection doesn't produce false alarms.

**The style guide is parsed at run time.** The banned lists live in `bible/style-guide.md` §8, not
in the Python, so the writing rules and the enforcement can never drift apart.

**`--selftest` proves the checks bite.** It seeds a deliberately broken copy of the manuscript and
asserts that all seventeen checks fire on it.

## Build it

```bash
python tools/gate.py
```

```powershell
powershell tools\build.ps1
```

Needs `python` (assembly), `pandoc` (EPUB/PDF), `ebook-convert` from Calibre (MOBI) and any LaTeX
engine for the PDF — `tectonic` is the light option. Machine-specific engine paths belong in
`tools/local.ps1`, which is gitignored. `powershell tools\build.ps1 -Check` reports what's
missing without building anything.

## Licence

The manuscript, the bible and the cover are © 2026 the author. All rights reserved — no
reproduction, distribution or derivative works without permission.

The tooling in `tools/` is published so it can be read and copied. If you want to reuse it in your
own project, open an issue and ask; the answer will almost certainly be yes.
