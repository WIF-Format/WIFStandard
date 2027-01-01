# Yarn collections (`.wifyarn`) — proposal

> **This is an early draft for discussion, not a standard.** Nothing here is decided.
> No software should implement it yet.

The [guide](wifyarn_v1_guide.md) explains the format, the [schema](wifyarn.schema.json) is the
specification, and [`example-mill.wifyarn`](example-mill.wifyarn) is a complete file. This page gives the
reasons.

## Why a shared format

Weavers choose yarns from many mills, and every weaving program needs the same facts about them: the
size, the fiber, the yards per pound and the colors. Today each program types those in again. With a
shared format, a mill or shop can publish its yarns once, and every program can read them.

## Why it is separate from a draft

- **Different people write them.** A designer writes a draft. A mill or shop writes a yarn collection.
- **They are shaped differently.** A draft lists the few yarns it uses, each in one color. A mill has one
  yarn in many colors, and often several yarns in the same colors.
- **They change for different reasons**, so each has its own version number. A change to one does not
  affect the other.

A program can use yarn collections with any draft format. Where [WIF 2](https://developer.wif-format.org/v2/)
drafts describe the same thing, such as `size`, `fiber` and `yardsPerPound`, the names are the same, to
make copying easy.

## Why JSON, and why a schema

JSON is old, simple, and readable in every programming language. The schema describes what belongs in the
file, so any program can check a file before it is shared.

## Open questions

- **Mill ids.** Two people may choose different ids for the same mill. Should there be a shared list?
- **Other crafts.** `crafts` says what a yarn is sold for, so knitters and crocheters could use the same file.
  Should it be tied to weaving, and to the name WIF?
- **Names.** Is `.wifyarn` a good name for the file?

<div class="github-only" markdown="1">

---

© 2026 the WIF-Format contributors. Licensed under [CC BY 4.0](../../LICENSE).

</div>
