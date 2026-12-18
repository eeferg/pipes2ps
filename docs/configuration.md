# pipes2ps configuration guide

This guide explains the settings that control how pipes2ps lays out a
tune: page size, spacing, fonts, beams, titles and so on. Settings for
pipe music come first. After them come the general settings, grouped by
what they affect.

pipes2ps is an edition of Jean-François Moine's abcm2ps, so it accepts
everything abcm2ps does. Moine's own list of settings is at
http://moinejf.free.fr/abcm2ps-doc/ and covers a few rarely used
settings that this guide leaves out.

Contents

1. [Where settings go](#1-where-settings-go)
2. [A starting format file for pipe music](#2-a-starting-format-file-for-pipe-music)
3. [Pipe music](#3-pipe-music)
4. [Page layout](#4-page-layout)
5. [Spacing and line breaks](#5-spacing-and-line-breaks)
6. [Titles, headings and text](#6-titles-headings-and-text)
7. [Fonts](#7-fonts)
8. [Notes, stems, beams, slurs](#8-notes-stems-beams-slurs)
9. [Bars, repeats and bar numbers](#9-bars-repeats-and-bar-numbers)
10. [Chords, lyrics and several voices](#10-chords-lyrics-and-several-voices)
11. [Warnings and output](#11-warnings-and-output)
12. [Commands that are not settings](#12-commands-that-are-not-settings)

---

## 1. Where settings go

You can give a setting in four places. The later places override the
earlier ones:

| Where | How it is written | What it affects |
|---|---|---|
| A format file (`.fmt`), loaded with `-F name` | `staffsep 65pt` (no `%%`) | every tune in the run |
| The top of an ABC file, before the first `X:` | `%%staffsep 65pt` | every tune in that file |
| Inside one tune (header or body) | `%%staffsep 65pt` | that tune only; the next tune goes back to the file's setting |
| The command line | `--staffsep 65pt` | the whole run, and files can't change it |

**Write settings in a format file without `%%`.** In a `.fmt` file a
line that starts with `%%` is treated as a comment and silently
ignored. Lines starting with `%` or `#` are comments.

The format file `default.fmt` is read automatically if it exists. Use
`+F` to skip it. pipes2ps looks for format files in the current folder
first, then in the format folder (`/usr/local/share/pipes2ps` once
installed, or a folder you give with `-D`). The `.fmt` extension may be
left off: `-F eps` reads `eps.fmt`.

**Locking.** If a setting ends with the word `lock`, nothing read later
can change it. For example, `flatbeams no lock` in a format file wins
over `%%flatbeams yes` in a tune. Command-line options are locked in the
same way.

**Kinds of values.**

- **Yes/no:** `1`, `yes` or `true` turn a setting on; `0`, `no` or
  `false` turn it off.
- **Lengths** take a unit: `pt` (points, 1/72 inch), `in`, `cm` or `mm`.
  Without a unit the number is in points. Page sizes and margins print a
  warning if you leave the unit off.
- **Staff units:** the music itself is measured in its own points before
  scaling. One staff space (the gap between two staff lines) is 6 of
  them, whatever the `scale` is.

**Checking.** `pipes2ps -H` lists every setting with its current value.
Combine it with your format file to see what that file does:
`pipes2ps -F eps -H`. Every default shown in this guide comes from
`-H`.

---

## 2. A starting format file for pipe music

This file is close to the one used for the Na Maragan collection.
Copy it, then change one setting at a time.

```
% pipe.fmt -- settings for pipe music

% Page (US Letter, 7.5 inch staff)
pagewidth 8.5in
pageheight 11in
leftmargin 0.5in
staffwidth 7.5in

% Size and spacing
scale 0.6
staffsep 65pt
stretchlast 1
gracespace 6 5.5 10

% Pipe look: level beams and slightly smaller note heads
uniformbeammelody 2 2
uniformbeamgracing 3.9 1.2
uniformbeams 1
noteheadscale 0.92

% Title on top, rhythm (R:) on the left and composer (C:) on the right
titleformat T , R-1 C1
titlefont Times-Roman 26
composerfont Times-Italic 16
infofont Times-Italic 16

% Print the B: (book) and N: (notes) fields under the tune
writefields BN

% Repeat endings: bracket over 1 to 4 bars
rbmin 1
rbmax 4

% Triplets: drawn with a slur instead of a bracket
tuplets 0 1 0
```

Run it with `pipes2ps -F pipe.fmt mytune.abc`.

---

## 3. Pipe music

### 3.1 The pipe keys

pipes2ps treats a tune as pipe music when its key is one of these:

| Key | Key signature printed |
|---|---|
| `K:HP` | none (the usual pipe style) |
| `K:Hp` | F♯ and C♯ |

Use `-p` on the command line to treat every tune as pipe music, whatever
its key. `K:HP,clef=none` (or `K:clef=none,HP`) prints pipe music with
no clef.

Pipe music changes these things automatically:

- Melody stems always point down.
- Gracenotes never get a slur to the melody note (`graceslurs` is
  ignored).
- When there is no `titleformat`, the rhythm (`R:`) is printed on the
  left above the music, as in pipe books, as long as `R` is turned on
  with `writefields`.
- `uniformbeams` gives level beams. In other keys it only changes beam
  thickness (see below).

### 3.2 Beams

| Setting | Default | What it does |
|---|---|---|
| `uniformbeams` | `0` | Level beams at the same height for every group (see below). |
| `uniformbeammelody` | `2 2` | Melody beam height and thickness. |
| `uniformbeamgracing` | `3.9 1.2` | Gracenote beam height and thickness. |
| `flatbeams` | `0` | Make every beam horizontal, at a height that depends on the notes. Same as `-f`. |
| `flatbeamgracing` | `0` | Make only gracenote beams horizontal. |

**Uniform beams** imitate the look of many printed pipe books. Every
melody beam sits at the same distance below the staff, and every
gracenote beam at the same distance above it, whatever the notes. Notes
without a beam (single gracenotes, quarter, half and whole notes) keep
their normal stems.

The two look settings take `<height> [<thickness>]`:

- **Height** is in staff spaces. It is measured from the staff to the
  outer edge of the beam: below the bottom line for melody beams, above
  the top line for gracenote beams. `3.9` puts gracenote beams level with
  the top of a single high A gracenote. A beam only moves further out if
  it would otherwise run into a note head.
- **Thickness** is in staff units (a staff space is 6, a melody stem
  0.7, a gracenote stem 0.6). The normal beams are 3.2 for melody notes
  and 1.8 for gracenotes. The thickness must stay under 5 for melody
  beams and under 3.5 for gracenote beams. Leave it out to keep the
  current value.
- The white gap between stacked beams (16th notes and shorter) stays the
  same, so thinner beams sit closer together.

The look settings do nothing until `uniformbeams` is on. That lets you
keep the look in the format file and switch it per tune:

```
% in the .fmt file
uniformbeammelody 2 2
uniformbeamgracing 3.9 1.2
uniformbeams 1
```

```
% in a tune that should keep ordinary beams, such as piobaireachd
%%uniformbeams 0
```

**Tunes that aren't in a pipe key** (whistle tunes, songs, fiddle
tunes) keep their normal beam heights and slopes when `uniformbeams` is
on. They still get the same beam thickness and spacing, so a book that
mixes pipe tunes with other tunes looks consistent.

Uniform beams apply only when there is one voice on the staff. With
several voices on a staff, beams are drawn as usual.

**Some heights and thicknesses to try:**

| Look | `uniformbeammelody` | `uniformbeamgracing` |
|---|---|---|
| Default | `2 2` | `3.9 1.2` |
| Closer to the staff | `1.5 2` | `3.5 1.2` |
| Bolder gracenote beams | `2 2` | `3.9 1.5` |
| Heavier, like the normal beams | `2 3.2` | `3.9 1.8` |

### 3.3 Note heads and gracenotes

| Setting | Default | What it does |
|---|---|---|
| `noteheadscale` | `1` | Scales melody note heads. `0.92` makes them exactly one staff space high (the normal heads are a little taller). Stems and beams don't move. It applies in every key, so mixed books stay alike. Gracenotes are not changed. **With `musicfont`, set it back to `1`** (see below). |
| `gracespace` | `6.5 8 12` | Space around gracenotes, in staff units (a staff space is 6): before the first gracenote, between gracenotes, and after the last gracenote (before its melody note). Each must be 25 or less. See below for values that suit pipe music. |
| `graceslurs` | `1` | Draw a slur from gracenotes to their melody note. Never drawn in pipe keys. Same as `-G` (off). |
| `graceword` | `0` | Let lyrics (`w:`) attach to gracenotes. |

**Gracenote spacing.** The default spacing suits the odd gracenote in
other music. Pipe tunes carry a gracenote or a movement on most melody
notes, and at the default spacing a doubling, grip or taorluath takes so
much room that lines easily become overfull. Pulling the gracenotes
together, mainly by reducing the middle value, keeps the movements
compact:

| | before | between | after |
|---|---|---|---|
| Default | 6.5 | 8 | 12 |
| Na Maragan collection | 6 | 5.5 | 10 |
| `piobaireachd.abh` | 7 | 6 | 12 |

The middle value has the most effect, because it applies once for every
gracenote after the first in a movement. If lines still come out
overfull, also reduce `scale`.

**Note head size with a music font.** The 0.92 figure is for the
note heads built into pipes2ps, which are a little taller than a staff
space. The heads of an SMuFL music font (`musicfont`, for example
Bravura) are already designed to fit one staff space, so 0.92 would make
them about 8% too small. If a format file sets both, change it to
`noteheadscale 1`.

### 3.4 Piobaireachd

The file `piobaireachd.abh` adds the Piobaireachd Society style of
writing movements as letters under the note (`!taor!`, `!crun!` and so
on). Include it at the top of the ABC file, before the first `X:`:

```
%%abc-include piobaireachd.abh
```

It also sets `uniformbeams 0`, `flatbeams 0`, `gracespace 7 6 12`,
`staffsep 38pt` and `scale 0.54` for those tunes. See
[piob/README.md](../piob/README.md) for the full list of markers.

---

## 4. Page layout

| Setting | Default | What it does |
|---|---|---|
| `pagewidth` | `21.59cm` (8.5in) | Paper width. |
| `pageheight` | `27.94cm` (11in) | Paper height. For A4 use `21cm` and `29.7cm`. |
| `landscape` | `0` | Turn the page sideways. Same as `-l`. |
| `topmargin` | `1cm` | Space above the first item on the page. |
| `botmargin` | `1cm` | Space below the last item. |
| `leftmargin` | `1.78cm` | Left margin. Same as `-m`. |
| `rightmargin` | `1.78cm` | Right margin. |
| `staffwidth` | (from the margins) | Staff length. This sets `rightmargin` to page width minus left margin minus staff width, so give `pagewidth` and `leftmargin` first. Same as `-w`. |
| `gutter` | `0` | Shift odd pages right and even pages left by this much, for binding. |
| `scale` | `0.75` | Size of everything on the page except the header and footer. `0.6` is 80% of the default size. Same as `-s`. |
| `pagescale` | `1` | The same as `scale`, but relative: `pagescale 1` is `scale 0.75`. Use one or the other. |
| `oneperpage` | `0` | Start every tune on a new page. Same as `-1`. |
| `splittune` | `0` | `0`: move a tune to the next page if it doesn't fit. `1`: let tunes run over a page break. `odd` or `even`: keep a tune that doesn't fit on one page on a facing pair, starting on an odd or even page. Same as `-0`. |
| `bgcolor` | none | Page background colour, in SVG output only. |

**EPS files for a LaTeX book.** If the book sets its own margins, give
the EPS no margins at all:

```
pagewidth 7.5in
leftmargin 0
staffwidth 7.5in
```

---

## 5. Spacing and line breaks

### 5.1 Vertical spacing

All of these lengths are in points unless you give a unit.

| Setting | Default | What it does |
|---|---|---|
| `topspace` | `22` | Space above the title. |
| `titlespace` | `6` | Space above the title text. |
| `subtitlespace` | `3` | Space above a second `T:` line. |
| `composerspace` | `6` | Space above the composer and origin. |
| `infospace` | `0` | Space above the rhythm and area lines. |
| `partsspace` | `8` | Space above part labels (`P:`). |
| `musicspace` | `6` | Space between the headings and the first staff. |
| `staffsep` | `46` | Space between one staff system and the next. Same as `-d`. Pipe music often uses about `65pt` to leave room for level beams and gracenotes. |
| `sysstaffsep` | `34` | Space between staves inside one system (several voices). |
| `maxstaffsep` | `2000` | Largest space allowed between systems. |
| `maxsysstaffsep` | `2000` | Largest space allowed between staves of one system. |
| `vocalspace` | `10` | Space above aligned lyrics (`w:`). |
| `wordsspace` | `0` | Space above lyrics printed after the tune (`W:`). |
| `textspace` | `14` | Space above text blocks. |
| `lineskipfac` | `1.1` | Line spacing in text, as a multiple of the font size. |
| `parskipfac` | `0.4` | Space between text paragraphs, as a multiple of the font size. |

### 5.2 Horizontal spacing

| Setting | Default | What it does |
|---|---|---|
| `notespacingfactor` | `1.414` | How much more space a note gets than one half its length (1 to 2). Lower values make short and long notes more alike. |
| `maxshrink` | `0.65` | How much a line may be squeezed when lines are broken automatically: 0 means not at all, 1 as much as possible. Same as `-a`. |
| `stretchstaff` | `1` | Stretch every full line to the staff width. |
| `stretchlast` | `0.25` | How much the last line of a tune is stretched: `0` leaves it at its natural length, `1` always fills the line. Values in between stretch it only when it is already nearly full. |
| `indent` | `0` | Indent the first line of each tune. Same as `-I`. |

### 5.3 Line breaks

By default a new line in the ABC source starts a new line of music.

| Setting | Default | What it does |
|---|---|---|
| `continueall` | `0` | Ignore the line ends in the source and break lines automatically. Same as `-c`. |
| `barsperstaff` | `0` | Break lines automatically to put this many bars on each line (0 = off). Same as `-B`. |
| `breaklimit` | `0.7` | When breaking automatically, how full a line must be (0.5 to 1) before a break is allowed somewhere other than a bar line. |
| `breakoneoln` | `1` | End beams at the end of each source line. |
| `alignbars` | `0` | For single-voice tunes: line up the bar lines of this many lines. |

---

## 6. Titles, headings and text

### 6.1 Which fields are printed

`writefields <letters> [yes|no]` turns the printing of ABC fields on or
off. The default is `CMOPQTWw`. Without `yes` or `no`, the letters are
turned on:

```
writefields BN        % also print B: (book) and N: (notes)
writefields Q no      % don't print the tempo
```

| Letter | Field |
|---|---|
| `A` | area |
| `B` | book |
| `C` | composer |
| `D` | discography |
| `H` | history |
| `M` | time signature |
| `N` | notes |
| `O` | origin |
| `P` | parts |
| `Q` | tempo |
| `R` | rhythm |
| `S` | source |
| `T` | title |
| `W` | lyrics printed after the tune |
| `w` | lyrics aligned under the notes |
| `X` | tune number in the title (same as `-x`) |
| `Z` | transcription notes |

The notes-type fields (`B`, `D`, `H`, `N`, `S`, `Z`) are printed after
the tune, in the history font.

### 6.2 Arranging the headings

| Setting | Default | What it does |
|---|---|---|
| `titleformat` | none | Arrange the heading fields yourself (see below). |
| `titleleft` | `0` | Put the title on the left instead of in the centre. |
| `titlecaps` | `0` | Print the title in capitals. |
| `titletrim` | `1` | Move a short ending like `, The` to the front of the title ("Barren Rocks of Aden, The" becomes "The Barren Rocks of Aden"). `0` turns this off. A higher number sets the longest ending to move, in characters. |
| `aligncomposer` | `2` | Where the composer goes when there is no `titleformat`: a negative number puts it on the left, `0` in the centre, a positive number on the right. |
| `infoline` | `0` | Print the rhythm and area on one line with the composer. |

**`titleformat`** lists field letters in the order to print them. A
letter alone is centred, `-1` after it puts it on the left, and `1` puts
it on the right. A comma starts a new line. For example:

```
titleformat T , R-1 C1
```

This puts the title on the first line. The second line has the rhythm on
the left and the composer on the right. That is the usual layout for
pipe music. To add the source on the right of a third line, use
`T , R-1 C1 , S1`.

### 6.3 Header and footer

| Setting | Default | What it does |
|---|---|---|
| `header` | none | Text at the top of each page. |
| `header2` | none | A second header line. |
| `footer` | none | Text at the bottom of each page. |
| `footer2` | none | A second footer line. |
| `dateformat` | `%b %e, %Y %H:%M` | How `$D` and `$d` print the date, using `strftime` codes. |

Separate the left, centre and right parts with `\t`. These codes are
replaced:

| Code | Replaced by |
|---|---|
| `$P` | the page number (`$P0` on even pages only, `$P1` on odd pages only) |
| `$T` | the title of the current tune |
| `$D` | today's date |
| `$d` | the date the ABC file was last changed |
| `$F` | the ABC file name |
| `$I<letter>` | an ABC field, for example `$IB` for the book |

```
header "$IB\t\t$P"
footer "\tNa Maragan collection\t"
```

When a header is set, `-N` (page numbers) is ignored.

### 6.4 Text blocks

| Setting | Default | What it does |
|---|---|---|
| `textoption` | `obeylines` | How text from `%%text` and `%%begintext` is laid out: `obeylines`, `justify`, `fill`, `center`, `right` or `skip` (don't print). |

---

## 7. Fonts

A font setting is `<font name> [encoding] [size]`. Use `*` as the name
to keep the current font and change only the size:

```
titlefont Times-Roman 26
composerfont * 16
```

The standard PostScript fonts are always available: `Times-Roman`,
`Times-Bold`, `Times-Italic`, `Helvetica`, `Helvetica-Bold`, `Courier`
and others. With Pango (the default build), any font installed on the
computer can be used in PostScript output.

| Setting | Default | Used for |
|---|---|---|
| `titlefont` | Times-Roman 20 | `T:` |
| `subtitlefont` | Times-Roman 16 | second and later `T:` lines |
| `composerfont` | Times-Italic 14 | `C:` and `O:` |
| `infofont` | Times-Italic 14 | `R:` and `A:` |
| `partsfont` | Times-Roman 15 | `P:` |
| `tempofont` | Times-Bold 15 | `Q:` |
| `historyfont` | Times-Roman 16 | `B:`, `N:`, `H:` and other notes after the tune |
| `textfont` | Times-Roman 16 | `%%text`, `%%begintext` |
| `wordsfont` | Times-Roman 16 | `W:` lyrics after the tune |
| `vocalfont` | Times-Bold 13 | `w:` lyrics under the notes |
| `gchordfont` | Helvetica 12 | chord symbols (`"G"`) |
| `annotationfont` | Helvetica 12 | annotations (`"^text"`) |
| `measurefont` | Times-Italic 14 | bar numbers |
| `repeatfont` | Times-Roman 13 | repeat ending numbers |
| `voicefont` | Times-Bold 13 | voice names |
| `headerfont` | Times-Roman 16 | the page header |
| `footerfont` | Times-Roman 16 | the page footer |

`setfont-1` to `setfont-4` define four extra fonts. You can switch to
them inside any text with `$1` to `$4`, and back with `$0`.

`musicfont <name>` uses an SMuFL music font (such as Bravura) for the
music symbols instead of the built-in drawings. Use `noteheadscale 1`
with it (see [3.3](#33-note-heads-and-gracenotes)). `pango 0` turns Pango
off.

---

## 8. Notes, stems, beams, slurs

| Setting | Default | What it does |
|---|---|---|
| `stemheight` | `21` | Normal stem length, in staff units (a staff space is 6). |
| `bstemdown` | `0` | Point the stem down on a note on the middle line (normally it follows the previous note). |
| `straightflags` | `0` | Straight flags on single eighth and shorter notes. |
| `squarebreve` | `0` | Square double whole notes. |
| `slurheight` | `1` | Slur curvature, as a multiple of the normal. |
| `tieheight` | `1` | Tie curvature, as a multiple of the normal. |
| `tuplets` | `0 0 0` | How triplets and other tuplets are marked (see below). |
| `cancelkey` | `1` | On a key change, print naturals to cancel the old key signature. |
| `custos` | `0` | Print a custos (a small note showing the next pitch) at the end of each line. Single voice only. |
| `abc2pscompat` | `0` | Make `M` in a tune mean tenuto, as in abc2ps, instead of a lower mordent. |

See also the beam and note head settings in [3. Pipe music](#3-pipe-music).
They work in any key.

**`tuplets <when> <shape> <number>`:**

- *when* the mark is shown: `0` automatic (no bracket over notes that
  are beamed together), `1` never, `2` always.
- *shape*: `0` automatic, `1` slur, `2` bracket.
- *number*: `0` the number (3), `1` no number, `2` a ratio (3:2).

`tuplets 0 1 0` marks triplets with the number 3 and a slur instead of a
bracket.

---

## 9. Bars, repeats and bar numbers

| Setting | Default | What it does |
|---|---|---|
| `measurenb` | `-1` | Bar numbers: `-1` none, `0` at the start of each line, `n` every n bars. Same as `-j`. |
| `measurefirst` | `1` | Number of the first bar. Same as `-b`. |
| `measurebox` | `0` | Draw a box around bar numbers. |
| `contbarnb` | `0` | Off: a second ending repeats the bar numbers of the first. On: number straight through. |
| `rbmin` | `2` | Shortest repeat-ending bracket, in bars, when the end isn't marked. |
| `rbmax` | `4` | Longest repeat-ending bracket, in bars. |
| `rbdbstop` | `1` | End a repeat-ending bracket at a double bar (`||`). |
| `dblrepbar` | `:][:` | How a double repeat (`::`) is drawn. |

---

## 10. Chords, lyrics and several voices

| Setting | Default | What it does |
|---|---|---|
| `gchordbox` | `0` | Draw a box around chord symbols. |
| `capo` | `0` | Also print each chord transposed for a capo on this fret, in brackets. |
| `partsbox` | `0` | Draw a box around part labels. |
| `hyphencont` | `1` | Repeat a hyphen at the start of a line when a word in `w:` is split across lines. |
| `combinevoices` | `0` | Whether voices on one staff are drawn as chords where their rhythms match: `-1` never. Higher values combine more, and `3` also merges notes in unison into one head. |
| `shiftunison` | `0` | How to draw two voices on one staff when they hit the same note: `0` share the head, `1`, `2` or `3` shift one aside in different cases. |
| `staffnonote` | `1` | `0` hides staves that have no notes on a line (useful for scores with many voices). |
| `dynalign` | `1` | Line up dynamics marks on one line. |
| `autoclef` | `1` | Choose a treble or bass clef automatically when none is given. |

---

## 11. Warnings and output

| Setting | Default | What it does |
|---|---|---|
| `linewarn` | `1` | Warn when a line is too full ("line overfull"). |
| `keywarn` | `1` | At a key change at the end of a line, show the new key at the end of that line too. |
| `timewarn` | `0` | The same for a time signature change. |
| `decoerr` | `1` | Report unknown decorations (`!name!`). |
| `pdfmark` | `0` | Add PDF bookmarks: `1` for tune titles, `2` also for subtitles. |
| `setdefl` | `0` | Tell PostScript decoration code which way the stem points, for custom `%%deco` definitions that need it. |

---

## 12. Commands that are not settings

These `%%` commands go in ABC files and do something immediately.
They can't be used in a format file.

| Command | What it does |
|---|---|
| `%%abc-include file` | Read another ABC file here, such as `piobaireachd.abh`. |
| `%%format file` | Read a format file here. |
| `%%newpage` | Start a new page. |
| `%%vskip 1cm` | Add vertical space. |
| `%%sep` | Draw a short separating line. |
| `%%text …` | Print a line of text. |
| `%%center …` | Print a centred line of text. |
| `%%begintext` … `%%endtext` | Print a block of text. |
| `%%setbarnb n` | Set the number of the next bar. |
| `%%transpose n` | Transpose by n semitones. |
| `%%staves` / `%%score` | Arrange voices on staves. |
| `%%deco name …` | Define a new decoration (`!name!`). |
| `%%beginps` … `%%endps` | Add PostScript, for example to draw a new decoration. |
| `%%EPS file` | Insert an EPS picture. |
