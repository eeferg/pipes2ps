# Piobaireachd

PostScript add-ons for typesetting piobaireachd in the **Piobaireachd Society
style**. Movements are written as abbreviations under the note (T for
taorluath, C for crunluath, and so on) instead of every gracenote being drawn.
This material comes from the earlier `abc-piob` project.

| File | What it is |
|---|---|
| `piobaireachd.abh` | PostScript definitions and `%%deco` lines for the movement markers, plus layout defaults (gracenote spacing, staff separation, scale) |
| `example_piobaireachd.abc` | Ùrlar, Dithis singling and Taorluath variations, a marker test, and a "written vs played" key |

## Using it

Put the include line **before** the first `X:`, so it applies to every tune in
the file:

```abc
%%abc-include piobaireachd.abh
X:1
T:Glengarry's Lament
R:Piobaireachd
...
```

`pipes2ps` looks for the file in three places, in order:

1. the tune's folder
2. the current folder
3. the format folder (`/usr/local/share/pipes2ps` once installed, or whatever
   folder you name with `-D`)

`make install` copies `piobaireachd.abh` into the format folder, so tunes
anywhere can include it.

> Older files used `I:abc-include piobaireachd.abh` inside the tune header.
> Current versions of abcm2ps and pipes2ps reject that with "Unexpected EOF in
> header definition"; use the `%%abc-include` line above.

## Markers

| Decoration | Draws | Meaning |
|---|---|---|
| `!taor!` | T under the note | taorluath |
| `!taorm!` | T′ | taorluath a mach |
| `!crun!` | C | crunluath |
| `!crunm!` | C′ | crunluath a mach |
| `!crunbrea!` | crunluath breabach marker | crunluath breabach |
| `!ttrip!` | taorluath fosgailte tripling mark | taorluath fosgailte |
| `!cfermata!` | full-size fermata | pause over a cadence |
| `!fmt!` | fermata-style hold (`hld`) | held note |
| `!incrun!` | C inside the staff | defined but commented out in the `.abh` (MacCrimmon's Sweetheart) |

Movements that the Piobaireachd Society books write out in full (for example
`{gde}`, `{GdG}` or the cadence `{ge4d}`) stay as ordinary ABC gracenotes.

## Known issues

- Some markers sit slightly off their note; the PostScript placement still
  needs tuning (carried over from abc-piob).
- `%%scale 0.54` in the `.abh` suits a full-page setting. Override it after
  the include line if your layout differs.

## Future

The Piobaireachd Society style is one way to write piobaireachd. A more
literal notation, with every movement drawn as gracenotes, is a possible later
addition.
