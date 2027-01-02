# Weaving Information File (WIF) 2 — Guide

> **Draft proposal, not a standard.** Nothing here is decided, and no software should implement
> it yet. The reasoning and open questions are in the [proposal](proposal.md).

WIF 2 is a proposed successor to the 1997 WIF format, written in [JSON](https://www.json.org/)
instead of INI text. It follows the way weaving magazines lay out a project. If you can read the
charts on the page, you should be able to find each part of them in the file.

This guide is for two readers: a **weaver**, who knows what a threading or a tie-up is but not how
it is stored, and a **developer**, who needs to read or write the file correctly. For weaving words
such as *end*, *shaft* and *tie-up*, see
[Weaving terms](https://developer.wif-format.org/glossary.html).

A WIF 2 file holds one draft, and has the extension `.wif2`.

### The specification is the schema

The exact rules for every field are in the JSON Schema **[`wif2.schema.json`](wif2.schema.json)**
(JSON Schema Draft 2020-12). Where this guide and the schema disagree about a field, the schema
wins. What a program must do with the fields is in [The rules](#the-rules). Any JSON Schema
validator will check a file, for example in Python:

```
python3 -m pip install jsonschema
python3 -c "import json, jsonschema; jsonschema.validate(json.load(open('two-towels.wif2')), json.load(open('wif2.schema.json')))"
```

---

## From the page to the file

| On the page | In the file |
| --- | --- |
| Threading 1, 2, 3, 4, read from right to left | `{ "type": "ends", "shafts": [1, 2, 3, 4] }` |
| A bracket marked **10x** | `{ "type": "repeat", "times": 10, "of": [ … ] }` |
| Color order: 20 navy | `{ "type": "threads", "yarn": "navy", "count": 20 }` |
| Treadle 1, then 2, then 1 and 3 together | `{ "type": "treadles", "picks": [[1], [2], [1, 3]] }` |
| "Weave about 20 inches, ending with a full repeat" | `"length": 20` on that section |
| "Hem", "border", "body" | The `name` of a section |
| Towel 1, Towel 2 | `pieces` |
| Blocks A and B in a [profile draft](https://developer.wif-format.org/glossary.html#profile-draft) | `{ "type": "block", "name": "A" }`, spelled out once under `blocks` |
| "Use tabby" | `tabby` on the section |
| Cream used doubled | A yarn of its own, with `"strands": ["cream", "cream"]` |
| Silver and blue held together | A yarn of its own, with `"strands": ["silver", "blue"]` |
| A floating selvedge | `{ "type": "floating-selvedge", "yarn": "navy" }` |
| A space left in the threading as a mark | `{ "type": "marker" }` |
| 1-2 per dent in a 12-dent reed | `{ "dents": 12, "sley": [1, 2] }` |
| Rigid heddle: a slot, then a hole | `{ "type": "heddle-ends", "through": [["slot"], ["hole"]] }` |
| Up and pick-up stick | `{ "type": "heddles", "pickup": "A", "picks": [["up"]] }` |

---

## The file

A WIF 2 file is one JSON object, in **strict JSON**: no comments, no trailing commas. Programs
write it and read it; a person can read it, but should not have to edit it by hand.

| Field | Meaning |
| --- | --- |
| `wif` | Required. The version of the format, as text: `"2.0"`. See [Versions](#versions). |
| `$schema` | The address of the schema. Every program should write it. |
| `loom` | Required. The kind of loom. |
| `yarns`, `warp`, `weft` | Required. Described below. |
| `tieup`, `blocks`, `pickups`, `colorways` | Used by the drafts that need them. Described below. |
| `title`, `author` | The project's name and its designer's name — never contact details. |
| `structure` | The weave structure, such as `"Twill"`. |
| `weaveType` | How the cloth looks: `"balanced"` (default), `"warp-faced"`, `"weft-faced"`, `"double-weave"` or `"double-width"`. See [Drawing the cloth](#drawing-the-cloth). |
| `notes` | Free text; line breaks are written `\n`. |
| `rights`, `basedOn` | Who holds the copyright and what others may do; the draft or book it was adapted from. |
| `units` | `"inch"` (default) or `"cm"`, for every length and sett in the file. |
| `created` | The date, as `YYYY-MM-DD`. |
| `source` | The `program` and `version` that wrote the file. |
| `importedFrom` | Set when the file was converted from an older format, such as `"wif/1.1"`. |
| `extensions` | One program's own data. See [Extensions](#extensions). |

**Always write `$schema`.** It is the address of the rules for the file:

```json
"$schema": "https://developer.wif-format.org/v2/wif2.schema.json"
```

An editor can use it to check the file, and a person who opens the file can find out what it is. When reading a
file, use `wif` to tell what it is and which version. Do not depend on `$schema`, because it may be missing, or
the address may have changed.

### Versions

`"wif": "2.0"` has two numbers, with a dot between them.

- **The second number** goes up when something is added that an older program can safely ignore, such as a
  new field for notes. A program made for 2.0 can read 2.1, 2.2 and so on.
- **The first number** goes up when an older program would get the cloth wrong, or could not read the file.
  A new entry `type` is one example. A new word for `units` or `shed` is another.

So **check only the first number when reading**. If it is not `2`, do not open the draft, and tell the weaver
that it needs a newer version of the program. When writing, give the version that your program knows, and not
the one in a file that it read.

**A new word for `weaveType` can be added in 2.1**, because it changes only how the cloth is drawn. If you do
not know the word, open the draft anyway, and draw it as `balanced`.

The version is text because `2.10` comes after `2.9`, but as a number it would be the same as `2.1`.

### The loom

```json
"loom": { "type": "shaft", "shafts": 4, "treadles": 6 }
```

The `type` is `"shaft"` or `"rigid-heddle"`. A shaft loom has `shafts` and may have `treadles`; its
`shed` is `"rising"` (default) or `"sinking"`. A rigid-heddle loom may have more than one of
`heddles`.

---

## Yarns

Every yarn is listed once, under a short readable id. An entry says enough to buy the yarn, or to find a
substitute.

```json
"yarns": {
  "navy": {
    "letter": "v", "color": "#1F3A6B", "colorName": "Navy", "colorNumber": "123",
    "maker": "Example Mill", "line": "Everyday Cotton",
    "size": "8/2", "fiber": "100% cotton", "yardsPerPound": 3360
  }
}
```

**The id is only a name inside this file.** Here it is `"navy"`, and the color orders use it to say which
yarn they mean. It is not the mill's name or number for the color, and `"navy"` in another file can be a
different yarn.

**Each yarn needs an id of its own.** If two yarns differ in any way, such as the color, the size or the
fiber, they are two entries. So if a draft uses the same navy in two sizes, `"navy"` is not enough, and the
ids should say which is which:

```json
"yarns": {
  "navy-8/2":  { "color": "#1F3A6B", "colorName": "Navy", "size": "8/2",  "yardsPerPound": 3360 },
  "navy-16/2": { "color": "#1F3A6B", "colorName": "Navy", "size": "16/2", "yardsPerPound": 6720 }
}
```

Do not use the same id twice. Many programs would keep only the last one, without a warning.

Everything in an entry is optional. `letter` is what stands for the yarn in a chart. `size` is written the way a
weaver writes it; no program has to understand it. `yardsPerPound` (or `metersPerKilogram`) lets a
program work out how much to buy. `collectionId` is an id that an app can use to find the yarn in its
own database, its [extension](#extensions), or a yarn collection that a mill or shop shares. There is no
rule for how it is made, so another app may not understand it. The rest of the entry is still filled
in, so that the draft can be read without it.

### Strands held together

Weavers sometimes hold two or more strands together and use them as one thread. It may be the same yarn doubled,
because one strand is too thin, or two yarns together, to blend their colors. Make that a yarn of its own, and
list its `strands`:

```json
"yarns": {
  "silver": { "color": "#C0C0C0", "colorName": "Silver", "yardsPerPound": 3360 },
  "blue":   { "color": "#1F3A6B", "colorName": "Blue",   "yardsPerPound": 3360 },
  "silver-blue": { "color": "#7A8CA8", "colorName": "Silver and Blue", "strands": ["silver", "blue"] }
}
```

- **It is still one thread**: one end or one pick. The color order uses it like any other yarn.
- **The `color` is the one to draw it in**, which the weaver chooses. It stands for the strands together.
- **When working out how much yarn to buy, count the strands.** 10 yards of `silver-blue` is 10 yards of silver
  and 10 yards of blue. For a yarn used doubled, `"strands": ["cream", "cream"]`, it is 20 yards of cream.
- **A strand cannot have strands of its own.**

### Colorways

The same draft in other colors. Each colorway lists only the yarns that change, under the ids they replace:

```json
"colorways": [
  { "name": "Forest", "yarns": { "navy": { "color": "#24523B", "colorName": "Forest" } } }
]
```

The new entry takes the place of the whole old one. So if a yarn with `strands` changes color, list its `strands`
again. If one of its strands changes, it usually needs a new `color` too.

---

## Entries and their types

The threading, the picks, the color orders and the pick-up patterns are lists, and every entry in
them is an object with a `type`. The type alone says which fields the entry has, so a program never
has to guess from its shape.

One type is in all four lists: `repeat`, a bracket on the page. `times` is how many times to repeat
what is in `of`. `label` is what the chart calls this part, such as `"border"`; leave it out if the chart has
no name for it. A repeat can have another repeat inside it, but no deeper, so that the draft can still be
printed and read.

```json
{ "type": "repeat", "label": "border", "times": 10, "of": [ { "type": "ends", "shafts": [1, 2, 3, 4] } ] }
```

---

## The warp

```json
"warp": {
  "sett": 20,
  "reeds": [ { "dents": 10, "sley": [2] }, { "dents": 12, "sley": [1, 2, 2] } ],
  "takeUp": 8, "loomWaste": 30,
  "threading": [
    { "type": "floating-selvedge", "yarn": "navy" },
    { "type": "repeat", "times": 60, "of": [ { "type": "ends", "shafts": [1, 2, 3, 4, 3, 2] } ] },
    { "type": "ends", "shafts": [1] },
    { "type": "floating-selvedge", "yarn": "navy" }
  ],
  "colorOrder": [
    { "type": "threads", "yarn": "navy", "count": 20 },
    { "type": "repeat", "times": 8, "of": [
      { "type": "threads", "yarn": "natural", "count": 36 },
      { "type": "threads", "yarn": "gold", "count": 4 }
    ] },
    { "type": "threads", "yarn": "natural" },
    { "type": "threads", "yarn": "navy", "count": 20 }
  ]
}
```

**The threading** says where each end goes, starting with the end nearest the tie-up. That is the right
side of the chart, because weavers read the warp from right to left:

| `type` | Fields |
| --- | --- |
| `ends` | `shafts`: the shaft for each end in turn. |
| `multi-shaft-end` | `shafts`: all the shafts of **one** end. This is rare. |
| `heddle-ends` | `through`: on a rigid heddle, where each end goes, `"hole"` or `"slot"`. Each end is a list with one entry for each heddle, from back to front: `[["slot"], ["hole"]]` for two ends with one heddle, or `[["hole", "slot"]]` for one end with two. |
| `floating-selvedge` | `yarn`: the yarn it is made of. |
| `marker` | `label`: what the mark is for, if it has a name, such as `"center"`. `color`: the color to show it in, written as `#rrggbb`, if the weaver chose one. |
| `block` | `name`: a block from `blocks.threading`. |
| `repeat` | `times`, `of` and, if it has a name, `label`. |

**The color order** says which yarn each end is, starting from the same end. It is a separate list
because the colors and the threading often repeat on different cycles.

| `type` | Fields |
| --- | --- |
| `threads` | `yarn`: the id of the yarn. `count`: how many threads in a row; 1 if left out. `sett`: only for threads that are closer together or farther apart than the rest. |
| `repeat` | `times`, `of` and, if it has a name, `label`. |

**The sett can change across the warp.** The `sett` of the warp is the usual one. Threads that are closer
together or farther apart than that have a `sett` of their own in the color order. Here the navy is at 20 ends
to the inch, and the gold stripe is packed in at 40:

```json
"sett": 20,
"colorOrder": [
  { "type": "threads", "yarn": "navy", "count": 40 },
  { "type": "threads", "yarn": "gold", "count": 20, "sett": 40 }
]
```

The 40 navy ends are 2 inches wide, and the 20 gold ends are half an inch.

**The length of the warp is not in the draft,** because it is a total. Add up the woven length of every piece,
the space between them, `takeUp` and `loomWaste`. Take-up is the extra warp that is used up by bending over and
under the weft. Loom waste is the warp that cannot be woven, and any extra for sampling.

`reeds` lists the reeds that suit the draft, preferred one first. `sley` is how many ends go in each dent,
repeated across the warp. A `0` is an empty dent: `[2, 2, 0, 0]` is two dents with 2 ends each, and then two
empty ones.

**A [floating selvedge](https://developer.wif-format.org/glossary.html#floating-selvedge) is a thread, but it has no heddle.** It can only be the first or
the last entry in the warp's threading. It has its own `yarn`, and the color order skips it. Count it when
working out how much yarn to buy, but not when counting heddles.

**A marker is not a thread.** It is a mark that the weaver left, such as between two
[bouts](https://developer.wif-format.org/glossary.html#bout). Show it in the chart, as a space or a line, and keep it when saving the file. Do not count
it. The color order skips it, and its own `color` is only for showing the mark. It does not change the cloth.

```json
"threading": [
  { "type": "floating-selvedge", "yarn": "navy" },
  { "type": "ends", "shafts": [1, 2, 3, 4] },
  { "type": "marker" },
  { "type": "ends", "shafts": [1, 2, 3, 4] },
  { "type": "floating-selvedge", "yarn": "navy" }
]
```

This warp has 10 threads: 8 ends on shafts, and 2 floating selvedges. The first color in the color order is for
the first end on shaft 1.

---

## The tie-up

One entry for each treadle, in order: the shafts tied to it. Here treadle 1 is tied to shafts 1
and 2.

```json
"tieup": [ [1, 2], [2, 3], [3, 4], [1, 4], [1, 3], [2, 4] ]
```

**A treadle that is not tied to anything is an empty list.** Weavers leave treadles empty to keep the ones for
each foot apart. Here the pattern is on treadles 1 to 4, the plain weave is on 7 and 8, and 5 and 6 are empty:

```json
"tieup": [ [1, 2], [2, 3], [3, 4], [1, 4], [], [], [1, 3], [2, 4] ]
```

Do not leave out the empty lists, because the treadles after them would get the wrong numbers. A treadle can
also be tied but never pressed in the draft. For example, a weaver may use plain weave treadles only to weave
in some scrap yarn or toilet paper, which spreads the warp at the start and keeps two towels apart. It is taken
out later, so it is not in the draft.

---

## The weft

The weft is a list of **pieces**, each one thing cut from the warp. A piece is a list of
**sections**, in the order they are woven.

```json
"weft": {
  "sett": 20,
  "pieces": [
    { "name": "Towel 1", "make": 2, "sections": [
      { "name": "hem", "length": 2,
        "picks": [ { "type": "treadles", "picks": [[5], [6]] } ],
        "colorOrder": [ { "type": "threads", "yarn": "navy" } ] },
      { "name": "body", "length": 30,
        "picks": [ { "type": "treadles", "picks": [[1], [2], [3], [4], [3], [2]] } ],
        "colorOrder": [ { "type": "threads", "yarn": "natural" } ] },
      { "name": "hem", "length": 2,
        "picks": [ { "type": "treadles", "picks": [[5], [6]] } ],
        "colorOrder": [ { "type": "threads", "yarn": "navy" } ] }
    ] }
  ]
}
```

The `length` of a section is measured on the loom. This towel is 2 + 30 + 2 = 34 inches long on the loom. It
will be shorter after it is hemmed and washed.

A piece may have its own `tieup` and `sett`, and `make` says how many to weave just like it. A section may have
its own `sett` too, such as a hem that is beaten closer than the body.

**The space between pieces.** `spaceBetween` is how much warp to leave between one piece and the next, for
cutting them apart or for fringe. It goes next to `pieces`:

```json
"weft": { "sett": 20, "spaceBetween": 2, "pieces": [ … ] }
```

Count every piece that `make` repeats: three towels have two spaces between them. The space uses up warp, so add
it when working out how long the warp must be. It has no picks in the draft, even if the weaver fills it with
scrap yarn or toilet paper.

Every section has a `colorOrder`, which works like the one in the warp, and a list of `picks`:

| `type` | For | Fields |
| --- | --- | --- |
| `treadles` | Looms with a tie-up | `picks`: for each pick, a list of the treadles to press. |
| `lift` | Table and dobby looms | `picks`: for each pick, a list of the shafts to lift. |
| `heddles` | Rigid heddle | `picks`: for each pick, a list with the position of each heddle, from back to front: `"up"`, `"down"` or `"neutral"`. `pickup`: the pick-up stick used for these picks, if any. |
| `marker` | All | `label` and `color`, as in the threading. It is not a pick. |
| `block` | All | `name`: a block from `blocks.weaving`. |
| `repeat` | All | `times`, `of` and, if it has a name, `label`. |

Each pick is always a list, even if it has only one treadle in it. An empty list is a pick with
nothing pressed or lifted.

**Tabby.** A tabby pick follows each pick of the section, or comes before it if `first` is true:

```json
"tabby": {
  "picks": [ { "type": "treadles", "picks": [[1], [2]] } ],
  "colorOrder": [ { "type": "threads", "yarn": "cream" } ]
}
```

**Pick-up sticks** are named under `pickups`. The pattern covers the slot ends only. Its entries are
`slots`, which say whether each slot end goes `"over"` or `"under"` the stick, and `repeat`.

```json
"pickups": { "A": [ { "type": "slots", "stick": ["over", "under"] } ] }
```

---

## Blocks

Use a block for any part that is used more than once, such as the blocks of a
[profile draft](https://developer.wif-format.org/glossary.html#profile-draft), or a motif
that several towels share. It is spelled out once, then used by name. A block can have a repeat in it, but
not another block.

```json
"blocks": {
  "threading": {
    "A": [ { "type": "ends", "shafts": [1, 3, 2, 3] } ],
    "B": [ { "type": "ends", "shafts": [1, 4, 2, 4] } ]
  },
  "weaving": {
    "A": [ { "type": "treadles", "picks": [[3], [4], [4], [3]] } ],
    "B": [ { "type": "treadles", "picks": [[5], [6], [6], [5]] } ]
  }
}
```

The threading can then be written as the profile, here A, A, B:

```json
"threading": [
  { "type": "repeat", "times": 2, "of": [ { "type": "block", "name": "A" } ] },
  { "type": "block", "name": "B" }
]
```

That is 12 ends, on shafts 1, 3, 2, 3, then 1, 3, 2, 3, then 1, 4, 2, 4.
[`block-mat.wif2`](block-mat.wif2) is a whole draft that uses these two blocks.

---

## The rules

What a program needs to do to get every end and pick from the file:

1. **Write out the repeats and blocks.** The number of ends is whatever that gives.
   Leave out the markers, and set aside the floating selvedges, which are not part of the rules below.
2. **Match the threading with the color order.** Both begin at the same end. The shorter one starts
   over until the longer one is finished. If it does not come out even, warn the person.
3. **Do the same for the weft, section by section.** Both lists begin again at the start of each
   section, so a measured section cannot push later colors out of step.
4. **A section with a `length`** repeats its whole list of picks. The number of picks is the length
   times the sett, rounded to the nearest full repeat (a half rounds up), and never less than one
   repeat. Use the sett of the section if it has one, then the piece's, and then the weft's. A `sett` in
   the color order does not change the number of picks. The color order starts over, or stops, as needed.
5. **Add the tabby picks.** They count toward `length`. The tabby picks take turns, beginning with
   the first at the start of the section.
6. **Find the raised ends.** On a shaft loom, they are the ends on the shafts tied to the treadles
   pressed, or named in the lift plan. With a sinking shed, those ends go down instead. On a rigid
   heddle, `"up"` raises the ends in the holes, and `"down"` lowers them, leaving the slot ends on
   top. A pick-up stick also raises the slot ends that ride over it. With several heddles, if any
   heddle is up, only the ends in the holes of the raised heddles are up.
7. **Do not store totals.** Heddle counts, ends in each color, yardage and the length of the warp
   are worked out from the draft, so they can never disagree with it. The finished size is not in the draft either, because it
   depends on the hemming and washing. Put it in the instructions, or let the program estimate it.
8. **Do not store anything personal**: no contact details, yarn stash, or place in the weaving.
9. **Ignore fields you do not know**, but **do not skip an entry whose `type` you do not know**: the
   cloth would come out wrong. Say what it is, and do not weave from that part of the draft.
10. **Check the limits.** They are far above any real draft, and keep a damaged file from filling up the
    computer's memory. The schema checks only the first one.
    - `times` and `count` are at most 10,000.
    - Repeats are at most two deep: one inside another. If a repeat has a block in it, the repeats in
      the block count too.
    - A warp has at most 100,000 ends, and a piece at most 100,000 picks.

### A worked example

This follows rules 1 to 6 by hand, for a small draft. The whole file is
[`worked-example.wif2`](worked-example.wif2).

**The ends.** An *end* is one thread of the warp. The threading says which shaft each end is on:

```json
"threading": [
  { "type": "repeat", "times": 2, "of": [ { "type": "ends", "shafts": [1, 2, 3, 4] } ] },
  { "type": "ends", "shafts": [3, 2] }
],
"colorOrder": [
  { "type": "threads", "yarn": "navy", "count": 3 },
  { "type": "threads", "yarn": "gold", "count": 2 }
]
```

Write out the repeat: shafts 1, 2, 3, 4, then 1, 2, 3, 4 again, then 3, 2. That is 10 ends. The color
order has only 5 threads, so it starts over at end 6. Weavers read the warp from right to left, so end 1 is on
the right, as it is in a chart:

```text
    10     9     8     7     6     5     4     3     2     1   End
     2     3     4     3     2     1     4     3     2     1   Shaft
  gold  gold  navy  navy  navy  gold  gold  navy  navy  navy   Color
```

**The picks.** A *pick* is one pass of the weft. This section is measured, and the weft sett is 20 picks
to the inch:

```json
"length": 0.5,
"picks": [ { "type": "treadles", "picks": [[1], [2], [3], [4]] } ],
"colorOrder": [
  { "type": "threads", "yarn": "white", "count": 4 },
  { "type": "threads", "yarn": "red", "count": 4 }
]
```

Half an inch is 0.5 × 20 = 10 picks. The list has 4 picks, and 10 ÷ 4 is 2½ repeats. A half rounds up, so
weave it 3 times: 12 picks. The color order has 8 threads, so it starts over at pick 9, and stops when the
section does:

| Pick | Treadle | Color |
| --- | --- | --- |
| 1 | 1 | white |
| 2 | 2 | white |
| 3 | 3 | white |
| 4 | 4 | white |
| 5 | 1 | red |
| 6 | 2 | red |
| 7 | 3 | red |
| 8 | 4 | red |
| 9 | 1 | white |
| 10 | 2 | white |
| 11 | 3 | white |
| 12 | 4 | white |

**The raised ends.** The tie-up says which shafts each treadle moves, and this loom has a rising shed, so
those shafts go up:

```json
"tieup": [ [1, 2], [2, 3], [3, 4], [1, 4] ]
```

Treadle 1 raises shafts 1 and 2. The ends on those shafts are 1, 2, 5, 6 and 10. Here is every treadle,
with an `x` for each raised end and a dot for the others. End 1 is on the right again:

```text
  10   9   8   7   6   5   4   3   2   1   End
   x   .   .   .   x   x   .   .   x   x   Treadle 1
   x   x   .   x   x   .   .   x   x   .   Treadle 2
   .   x   x   x   .   .   x   x   .   .   Treadle 3
   .   .   x   .   .   x   x   .   .   x   Treadle 4
```

With a sinking shed, it would be the other way around: the ends marked `x` would go down.

---

## Drawing the cloth

`weaveType` says which threads show. It does not change how the draft is woven. Where a raised end
crosses a pick, the end is on top; everywhere else, the pick is on top. Draw end 1 on the right.

```json
"structure": "Rep weave",
"weaveType": "warp-faced"
```

| `weaveType` | What to draw |
| --- | --- |
| `balanced` | The thread that is on top at each crossing. |
| `warp-faced` | Only the warp. The ends are packed so closely that they hide the weft: for each pick, draw the raised ends side by side, with no gaps. |
| `weft-faced` | Only the weft. The picks are packed so closely that they hide the warp: for each end, draw the picks that go over it one after another, with no gaps. |
| `double-weave` | Only the top layer. The two layers take turns, so take the ends two at a time and the picks two at a time, beginning with the first. Where two ends cross two picks, draw the one thread that is on top of both threads it crosses. If there are two, draw the first. If there is none, draw the one on top where the first end crosses the first pick. |
| `double-width` | The same as `double-weave`. The layers are joined along one edge, so the cloth opens out to twice its width on the loom, as a blanket does. |

- **The width of double-width cloth** is twice its width on the loom. The `sett` counts the ends of both
  layers, so the width on the loom is the number of ends divided by the sett, as usual.
- **Tabby** has no type of its own. Its picks are listed apart from the others, under `tabby`, so a program
  can leave them out of the picture to make the pattern easier to see. It should say so, and still
  count them when weaving.

---

## Extensions

`extensions` lets a program save its own data in the file people share, under its own name:

```json
"extensions": { "example-program": { "zoom": 2 } }
```

- **A program does not have to keep another program's extensions.** It may leave them out when it
  saves the file. If the draft was changed, they might not match it any more.
- **Anything other programs could use belongs in the format, not in an extension.** If WIF 2 has no
  place for it, suggest an addition.
- The draft must be complete without them.

---

## Sharing an archive

A `.wif2` file can be shared on its own. To send more with it, put it in an
ordinary `.zip` file, which anyone can open without a weaving program:

```
draft.wif2          always
wif1/towel-1.wif    optional: WIF 1.1, for loom drivers and older programs
wif1/towel-2.wif
instructions.md     optional: Markdown, PDF, or both
instructions.pdf
images/             optional: pictures used by instructions.md
```

- If anything else in the archive disagrees with `draft.wif2`, `draft.wif2` is right.
- WIF 1.1 holds only one tie-up and one treadling, so there is **one WIF 1.1 file for each piece**,
  named after it. These files are made from `draft.wif2` when the archive is saved. They write out
  every repeat, and leave out the brackets, section names and colorways. A marker or a floating selvedge
  becomes shaft `0`.
- The files may be at the top of the zip or inside one folder, because many programs add a folder
  when they make a zip. A program should look in both places for `draft.wif2`.
- A program reads only the names above, ignores the rest, and never runs anything in the archive.

---

## For developers

Each kind of entry can be a class of its own, chosen by `type`, and no hand-written decoding is
needed. In Kotlin, for example, with `kotlinx.serialization`:

```kotlin
@Serializable
sealed interface ThreadingEntry {
    @Serializable @SerialName("ends")
    data class Ends(val shafts: List<Int>) : ThreadingEntry

    @Serializable @SerialName("repeat")
    data class Repeat(val times: Int, val of: List<ThreadingEntry>, val label: String? = null) : ThreadingEntry

    // … and one for each other type
}
```

`type` is the field that library looks for by default. Tell it to ignore unknown fields with
`Json { ignoreUnknownKeys = true }`; it still refuses an unknown `type`, as rule 9 asks.

---

## Reading WIF 1.1 files

The section-by-section mapping is in the [proposal](proposal.md#importing-a-11-file).

<div class="github-only" markdown="1">

---

© 2026 the WIF-Format contributors. Licensed under [CC BY 4.0](../LICENSE). The WIF format is by Ravi Nielsen (Maple Hill Software) and the 1996–97 WIF developer groups; original text © 1996, 1997 Ravi Nielsen. The format itself is a shared standard, owned by no one.

</div>
