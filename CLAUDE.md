# CLAUDE.md — pipes2ps

## What this is

**pipes2ps** is Ed's maintained edition of Jean-François Moine's **abcm2ps**. It
converts ABC notation to PostScript/SVG sheet music. The focus is Great Highland
Bagpipe, plus the Scottish, Irish and Manx tunes played alongside it. Planned:
basic chord notation for accompanying instruments.

It is one part of a suite:

- **pipes2ps:** ABC → score.
- **bww-abc** (`~/projects/bww-abc`): BWW ↔ ABC conversion.
- **A LaTeX tune-book framework (later):** `~/projects/abc-piob` holds
  its seed (`.tex` templates, the `makepdf`/`abc2eps`/`cleantex` scripts), and
  `na_maragan_collection` is the working example.

Moine is the author of the program; credit belongs to him.

## Naming rules (renamed from abcm2ps-ghb, 2026-11-27)

- The program, man page, install folders and repo are called **pipes2ps**. The
  name comes from `PROGNAME` in `config.h.in`; use that macro rather than a
  string literal.
- **Keep** the C source file names (`abcm2ps.c`, `abcm2ps.h`, …), so that
  upstream Fossil changes still merge cleanly.
- **Keep** every `abcm2ps` keyword that ABC files can contain: the
  `%%abcm2ps` pseudo-comment (`front.c`) and the `abcm2ps` command-line
  pseudo-option (`abcm2ps.c`). Tunes written for abcm2ps must behave the same.
- `make install` installs `pipes2ps` only. `make install-abcm2ps-link` adds
  `/usr/local/bin/abcm2ps → pipes2ps`, for scripts such as
  `na_maragan_collection/bin/abc2pdf.py` that call `abcm2ps`.

## Building

See the README (Ubuntu and macOS). Quick start: `./configure && make`, which
builds `./pipes2ps`. One compiler warning is upstream and expected.

## Checking a change doesn't alter output

Build the previous commit in a scratch worktree. Then typeset the bundled
`*.abc`, `piob/*.abc` and every tune in
`~/projects/na_maragan_collection/tunes` with both binaries (use
`-F na_maragan_collection/format/format.fmt`, and run in each tune's folder).
Compare the PostScript, ignoring the `%%Creator`, `%%CreationDate` and
`%CommandLine` lines. The rename was checked this way: 331 of 331 files were
identical. For a deliberate rendering change, expect differences only where
the change applies, and look at a rendered PDF (`ps2pdf`, then `pdftoppm`).

## Stable reference commit

`cd345d3` ("New release v8.14.3") is the most-tested version for bagpipe
music, if a newer version misbehaves.

## Project history

| Date | Event |
|---|---|
| 2024-09-08 | Last commit to the GitHub-hosted repo, v8.14.15 (`4b76515`). The repo was then archived. |
| 2025-02-02 | Moine resumed development on Fossil: https://chiselapp.com/user/moinejf/repository/abcm2ps |
| 2026-01-26 | Fossil snapshot used for the sync: `53e682e6675a14f5`, v8.14.18 |
| 2026-06-19 | Ed's edition created, with git history preserved, Fossil changes merged and the Pango fix applied |
| 2026-11-27 | Renamed abcm2ps-ghb → pipes2ps. Piobaireachd add-ons moved in from abc-piob. |
| 2026-12-18 | `%%uniformbeams`, `%%noteheadscale` and the configuration guide (`docs/configuration.md`) merged into main. |

## Changes in this edition

1. **Sync from Fossil, v8.14.15 → v8.14.18** (`a70427a`).
   - Temperament fallback; short-accidental check; `bool` → `boolv`.
   - Removed a flawed tuplet voice-combine block; font-substitution guard.
   - `configure`: `realpath` for `srcdir`.
   - `build.ninja`'s release target wasn't updated (it uses Fossil commands).
2. **Pango FreeType API → HarfBuzz** (`b22d2bf`, `subs.c`).
   - `pango_fc_font_lock_face` and related calls were replaced with
     `pango_font_get_hb_font`, `hb_font_get_glyph_name` and
     `hb_ot_name_get_utf8`.
   - The build is now clean on Ubuntu 24.04 (Pango 1.52).
3. **Gracenote notehead aligned with its stem** (`fdd2f8c`, `syms.c` `ghd`).
   - The PostScript notehead started at x+1.7, while the stem is at
     `GSTEM_XOFF` (x+2.3).
   - The SVG version was already right.
4. **Gracenote notehead 20% smaller** (`849106d`, `syms.c` and `svg.c`).
   - `ghd` now draws at `0.80 dup scale` from `3.06 1.5`, which replaces the
     2.45 offset tuning from fix 3.
5. **`K:clef=none,HP` and `K:HP,clef=none` combine** (`2835923`,
   `abcparse.c`).
6. **Upper mordent strokes widened** (`a62b419`, `syms.c`).
   - The thin strokes vanished in EPS → PDF conversion.
7. **Renamed to pipes2ps** (2026-11-27).
   - `PROGNAME`, usage text, version line, `%%Creator` and SVG generator
     strings.
   - Format folder `share/pipes2ps`; man page `pipes2ps.rst`.
   - `make install-abcm2ps-link`.
   - `piob/` (from abc-piob): the example's `I:abc-include` inside the header
     became a top-of-file `%%abc-include`; the old form fails with "Unexpected
     EOF in header definition".
   - Install now copies `piobaireachd.abh` into the format folder, so tunes
     anywhere can include it.

8. **`%%uniformbeams`** (merged 2026-12-18;
   `draw.c` `uniform_beam`, `format.c`).
   - Level heights are for pipe tunes only (`is_uniform`: `K:HP`, `K:Hp` or
     `-p`). Other keys keep their heights and slopes but get the same beam
     thickness and spacing, so mixed books look consistent.
   - `%%uniformbeams 0|1` is only the switch (default 0; `%%flatbeams` is
     unchanged). `%%uniformbeammelody <height> [<thickness>]` (default
     `2 2`) and `%%uniformbeamgracing <height> [<thickness>]` (default
     `3.9 1.2`) set the look. Keep them separate: a `.fmt` file defines the
     look, and a tune only turns it on or off.
   - Heights are staff spaces from the staff to the beam's outer edge. 3.9
     is the top of a single high A gracenote. Single gracenotes keep their
     normal height, like single melody notes. A beam moves out only to
     clear a notehead.
   - Thicknesses are points (melody stems are 0.7, gracenote
     stems 0.6). The white
     gap between stacked beams stays at 1.8 (melody) and 1.7 (gracenotes),
     so thinner beams sit closer together (`beam_shift`).

9. **`%%noteheadscale`** (merged 2026-12-18; `draw.c` `draw_scaled_head`).
   - Heads have no stroke, but the filled head is 6.5 high and the half head
     6.95, against a staff space of 6. 0.92 makes filled, half and whole
     heads 6.0 high. Default 1 (unchanged).
   - Heads scale about their stem side, so stems and beams don't move.
     Gracenotes are not affected.

10. **Short note of a dotted pair next to a tuplet** (2026-12-20;
   `draw.c` `dotted_pair_stub`).
   - In `A>B(3c/d/e/` (`L:1/8`) the extra beam of the `B` is now a stub
     pointing back to the dotted `A`. It used to be joined to the triplet,
     which was hard to read. The same goes for `(3c/d/e/d<f`.
   - Applies to every key, with or without gracenotes in between. Only
     tuplets: `A>Bc/d/` is unchanged. `!beambr1!` and `!beambr2!` still win.

## Work in progress

- **Chords for accompanying instruments:** branch
  `origin/feature/guitar-chord-formatting` has a `guitarchords.fmt` for chord
  diagram decorations, plus `tab.abc` experiments.
  `na_maragan_collection/format/` has related `gchords.fmt` and
  `guitar-marks.fmt`.
- **PostScript still in na_maragan_collection, to pull into pipes2ps later:**
  `format/gchords.fmt`, `format/guitar-marks.fmt` and `format/jazz.fmt`.
  `tunes/piobaireachd/piobaireachd.abh` is identical to `piob/piobaireachd.abh`
  as of 2026-11-27.
- **Piobaireachd marker placement** still needs PostScript tuning (see
  `piob/README.md`).

## Repository

- This edition: https://github.com/eeferg/pipes2ps
- Moine's ongoing work: https://chiselapp.com/user/moinejf/repository/abcm2ps
- The archived GitHub source: https://github.com/lewdlime/abcm2ps
