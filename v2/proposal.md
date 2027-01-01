# WIF 2 — proposal

> **This is an early draft for discussion, not a standard.** Nothing here is decided.
> No software should implement it yet.

## What this is

A sketch of a JSON successor to the 1997 WIF text format. The [guide](wif-format_v2_guide.md)
explains the format, the [schema](wif2.schema.json) is the specification, and the
[examples](README.md) are complete files. This page gives the reasons.

Files use the **`.wif2`** extension and are **strict JSON** — no comments. They are written and read by
tools, not hand-authored.

## Why JSON, and why a schema

Drafts must outlive the software that made them. The 1997 format has lasted for 30 years, and a
successor has to be at least as durable. JSON is old, simple, and readable in every programming
language, and its specification does not change. Binary formats save space that a small weaving
draft does not need.

What JSON lacks by itself is a description of what belongs in the file. The schema supplies that,
so any program can check a file before it is shared.

## Why follow the magazine page

Weavers have learned to read drafts from magazines and books for decades, and those pages carry
things WIF 1.1 cannot: brackets over the repeats, named parts such as a hem and a border, "weave
about 20 inches", and several different towels on one warp. Storing the draft in the same parts means
a program can print a page weavers already know, and can say where they are in it at the loom.

## Why a draft lists its own yarns

A draft says enough about each yarn to buy it or find a substitute, so it can be read without looking
anything up. A list of everything a mill or shop sells is a different thing, with different authors, so
it is a [separate proposal](https://developer.wif-format.org/yarns/v1/).

## Why the archive is a plain zip file

A draft can be shared with WIF 1.1 files and instructions in a `.zip`. An extension of its own would
let a program open the archive with a double-click, but people without that program could not open it
at all, and the WIF 1.1 files and instructions are mostly for them.

## What changes from 1.1

- **Yarns are listed once**, under readable ids such as `"navy"`. WIF 1.1 scatters a yarn's color,
  thickness and name across several sections.
- **Repeats are kept**, even one inside another, in the threading, treadling and color orders. WIF 1.1 writes
  out every thread.
- **The threading and the color order are separate lists**, and so are the treadling and the weft
  color order. They often repeat on different cycles: a threading may repeat 9 times while its
  colors repeat 3 times. An earlier version of this proposal put the yarn and the shaft in one list,
  which lost one set of brackets or the other.
- **Every entry in a list says what it is**, with a `type`. An earlier version of this proposal used
  bare numbers and words that looked more like the chart, but a program had to guess what each one
  was from its shape. Files are longer this way, and much easier to read correctly.
- **One warp can hold several pieces**, each with its own sections and, if needed, its own tie-up.
- **A section can be measured** instead of counted.
- **The draft says how the cloth looks**, with a `weaveType`. The same threading and treadling can be a
  balanced cloth or a warp-faced one, and a program cannot tell which from the draft alone. The list has
  only the types that change the picture or the width of the cloth.
- **Markers and floating selvedges say what they are.** In WIF 1.1, both are shaft `0`, so a program has to
  guess which one is a thread.
- **Blocks, tabby, yarns held together, the reed, colorways, pick-up sticks and the space between pieces** all
  have a place.
- **Rigid-heddle looms are described in their own terms**: holes and slots, up and down.
- **A section is written one way only**: treadles with a tie-up, or a lift plan, not both.
- **Programs can save their own data** in `extensions`, the way private sections work in 1.1. No
  program has to keep another's, and anything other programs could use belongs in the format.
- **`"wif": "2.0"`** marks the version. A reader checks only the number before the dot, and ignores fields it
  does not know, so 2.1 can add to the format without stopping older programs.

Everything the [WIF 1.1 guide](../v1.1/wif-format_v1_1_guide.md) already lists as obsolete — symbols,
zoom, bitmap, translations — is not carried over.

## Importing a 1.1 file

A converter writes `"importedFrom": "wif/1.1"`, one piece, and one section.

| WIF 1.1 | WIF 2 |
| --- | --- |
| `[WIF]` `Source Program` / `Source Version` | `source.program` / `source.version` |
| `[WIF]` `Date` (free text) | `created`, read leniently; dropped if it cannot be read as a date. Many programs write `April 20, 1997`, the date of the specification, which should also be dropped. |
| `[TEXT]` `Title` / `Author` | `title` / `author`. The address, email and telephone are dropped. |
| `[NOTES]` lines `1..n` | Joined with `\n` into `notes` |
| `[WEAVING]` `Shafts` / `Treadles` / `Rising Shed` | `loom.shafts` / `loom.treadles` / `loom.shed` |
| `[COLOR TABLE]` with `[COLOR PALETTE]` `Range` | `yarns`, one for each color used, with `color` rescaled to `#rrggbb` |
| `[WARP]` / `[WEFT]` `Spacing` / `Units` | `warp.sett` / `weft.sett` (1 divided by the spacing) and `units` (decipoints become inches) |
| `[THREADING]` | `warp.threading`, place 1 first, as `ends`. A place with no keyline, or with shaft `0`, becomes a `floating-selvedge` if it is the first or the last place, with the color of that place as its `yarn`. Anywhere else, it becomes a `marker`, with a `color` if that place has a keyline in `[WARP COLORS]`. |
| `[TREADLING]`, `[LIFTPLAN]`: a place that is empty or `0` | A `marker` |
| `[WARP COLORS]`, `[WARP SPACING]` | `warp.colorOrder`, without the places that became markers or floating selvedges; runs of the same yarn joined in one `threads` entry with a `count`; `sett` where it differs (1 divided by the spacing) |
| `[TIEUP]` + `[TREADLING]` | `tieup` and `treadles` picks. A treadle with no keyline, or with the value `0`, becomes an empty list in `tieup`. |
| `[LIFTPLAN]` | `lift` picks. If the file has both, prefer the tie-up and treadling. |
| `[WEFT COLORS]`, `[WEFT SPACING]` | The section's `colorOrder` |
| Private sections | A program may move what is in its own to the matching WIF 2 fields, or into `extensions`. It does not have to keep another program's. |
| `[* THICKNESS]`, `[* SYMBOL *]`, `[* ZOOM]`, `[BITMAP *]`, `[TRANSLATIONS]` | Dropped |

A program may look for repeats in a 1.1 file and suggest brackets, but should let the weaver decide.

## Open questions

- **Finishing steps.** Hemming and washing are left to the instructions in the archive. Should the
  main steps be in the draft?
- **Thread thickness.** Is `sett` in the color order enough for drawing thick and thin threads?
- **Sleying an uneven warp.** The color order can say that some threads are closer together, but `sley` only
  repeats one pattern across the whole warp. How should a draft say "2 per dent for 40 ends, 4 per dent for 20,
  and then skip 3 dents"? A real draft with crammed and spaced stripes would help to answer this.
- **Two warps**, such as a supplementary warp on its own beam, are not covered.
- **[Profile drafts](https://developer.wif-format.org/glossary.html#profile-draft) without threads.** `blocks` is for a profile draft in which each block is spelled out.
  There is no place yet for a profile alone, before the weaver has chosen a weave for it.
- **The file extension.** `.wif2` is a clean break. Is that better than reusing `.wif`?

<div class="github-only" markdown="1">

---

© 2026 the WIF-Format contributors. Licensed under [CC BY 4.0](../LICENSE). The WIF format is by Ravi Nielsen (Maple Hill Software) and the 1996–97 WIF developer groups; original text © 1996, 1997 Ravi Nielsen. The format itself is a shared standard, owned by no one.

</div>
