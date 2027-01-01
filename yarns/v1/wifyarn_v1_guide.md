# Yarn collections (`.wifyarn`) — Guide

> **Draft proposal, not a standard.** Nothing here is decided, and no software should implement
> it yet. The reasoning and open questions are in the [proposal](proposal.md).

A yarn collection is a file that a mill or shop can share, listing its yarns and the colors they come
in. A weaving program can read it to offer those yarns to a weaver. There is no weaving draft in it, and
it does not depend on any draft format.

### The specification is the schema

The exact rules for every field are in the JSON Schema **[`wifyarn.schema.json`](wifyarn.schema.json)**
(JSON Schema Draft 2020-12). Where this guide and the schema disagree about a field, the schema wins.
Any JSON Schema validator will check a file, for example in Python:

```
python3 -m pip install jsonschema
python3 -c "import json, jsonschema; jsonschema.validate(json.load(open('example-mill.wifyarn')), json.load(open('wifyarn.schema.json')))"
```

---

## The file

The file is one JSON object, in **strict JSON**: no comments, no trailing commas.
[`example-mill.wifyarn`](example-mill.wifyarn) is a complete one.

| Field | Meaning |
| --- | --- |
| `wifYarns` | Required. `"1.0"`, as text. It marks the file as a yarn collection, and gives the version of this format. See [Versions](#versions). |
| `$schema` | The address of the schema. Every program should write it. |
| `mills`, `colorLists` | Required. Described below. |
| `title` | The name of the collection. |
| `publisher` | The `name` and `website` of the mill, shop or person sharing it. |
| `updated` | The date of this edition, as `YYYY-MM-DD`. |
| `rights` | Who holds the rights to the color names, numbers and screen colors, and what others may do with them. |
| `source` | The `program` and `version` that wrote the file. |
| `notes` | Anything else about the collection. |
| `extensions` | One program's own data, under that program's name. Other programs ignore it, and do not have to keep it. |

**Always write `$schema`.** It is the address of the rules for the file:

```json
"$schema": "https://developer.wif-format.org/yarns/v1/wifyarn.schema.json"
```

An editor can use it to check the file, and a person who opens the file can find out what it is. When reading a
file, use `wifYarns` to tell what it is and which version. Do not depend on `$schema`, because it may be missing, or
the address may have changed.

### Versions

`"wifYarns": "1.0"` has two numbers, with a dot between them.

- **The second number** goes up when something is added that an older program can safely ignore. A program made
  for 1.0 can read 1.1, 1.2 and so on.
- **The first number** goes up when an older program would get the yarns wrong, or could not read the file.

So **check only the first number when reading**. When writing, give the version that your program knows, and
not the one in a file that it read.

**A new word can be added in 1.1** for `crafts`, for the `basis` of a screen color, or for the `system` of a
yarn count. If you do not know the word, read the rest of the file anyway. Treat an unknown `basis` as
`"unknown"`, and show the yarn's `size` in place of a count you cannot work out.

The version is text because `1.10` comes after `1.9`, but as a number it would be the same as `1.1`.

---

## Mills, color lists and yarns

A mill often dyes several yarns in the same colors, so the file has three levels, and each color is
written once:

| Level | Example | Holds |
| --- | --- | --- |
| `mills` | Example Mill | Name, country, website. A shop lists every mill it sells. |
| `colorLists` | Everyday Cotton | The `colors`, in the order to show them, and the `yarns` that come in them. |
| `yarns` | Everyday Cotton 8/2 | Size, fiber, yards per pound, crafts, suggested setts, how it is sold, and which colors it comes in. |

```json
"colorLists": [
  { "id": "cotton", "mill": "example-mill", "name": "Everyday Cotton",
    "colors": [
      { "id": "100", "name": "Natural", "color": "#EFE6D2" },
      { "id": "110", "name": "Navy", "color": "#1F3A6B" },
      { "id": "120", "name": "Gold", "color": "#D9A62E" }
    ],
    "yarns": [
      { "id": "8-2", "name": "Everyday Cotton 8/2", "size": "8/2", "yardsPerPound": 3360 },
      { "id": "16-2", "name": "Everyday Cotton 16/2", "size": "16/2", "colors": ["100", "110"] }
    ] }
]
```

- **Which colors.** A yarn comes in every color in its list, unless it names them in `colors`. Here
  the 8/2 comes in all three, and the 16/2 in two.
- **The same color on another yarn.** If the dye looks different on one yarn in the list, give that
  yarn its own color under `screenColors`. If the yarns are in different lists, give both colors the
  same `dye`.
- **Ids never change**, even when a color is discontinued. They only have to be different from the
  others in the same file, so two files may use different ids for the same mill.
- **Screen colors are approximate.** `basis` says how each was found, such as `"measured"` or
  `"from-photo"`.
- **Not included:** prices and stock, which change too often, and what a weaver owns, which is
  personal.

---

## Describing one yarn

Only `id` and `name` are required. This is one yarn with everything that helps someone to choose it:

```json
{
  "id": "8-2", "name": "Everyday Cotton 8/2", "size": "8/2",
  "fiber": "100% cotton", "finish": "unmercerized", "yardsPerPound": 3360,
  "crafts": ["weaving"],
  "setts": [
    { "structure": "plain weave", "endsPerInch": 18, "endsPerInchUpTo": 20 },
    { "structure": "twill", "endsPerInch": 20, "endsPerInchUpTo": 24 }
  ],
  "putUps": [ { "kind": "cone", "grams": 227, "yards": 1680 } ]
}
```

- **`crafts`** is what the yarn is sold for: `"weaving"`, `"knitting"`, `"crochet"`, `"embroidery"` or
  `"spinning"`. If none of these fits, use another word, in lowercase, with hyphens for spaces. A program
  ignores a word it does not know. If `crafts` is left out, it means that nobody has said, and not that the
  yarn is wrong for weaving.
- **`setts`** are the setts that the mill suggests, one for each weave. This one says 18 to 20 ends per inch
  for plain weave. Leave out `endsPerInchUpTo` if it is not a range. A mill that works in centimeters uses
  `endsPerCentimeter` and `endsPerCentimeterUpTo`.
- **`putUps`** are the ways the yarn is sold, such as a cone, a tube or a skein. Give the weight in `grams`, and
  the length in `yards` or `meters`.
- **Lengths by weight** can be `yardsPerPound` or `metersPerKilogram`.

---

## Using a yarn in a draft

A weaving program that puts one of these yarns in a draft should copy what the weaver needs to know, as far as
the draft's format has a place for it. Then the draft can still be used if the collection is lost.

- **[WIF 2](https://developer.wif-format.org/v2/)**, which is still a proposal, has a place for the mill, the name
  and size of the yarn, the color's name, number and screen color, the fiber, and the yards per pound.
- **[WIF 1.1](https://developer.wif-format.org/v1.1/)** has a place only for the screen color, in
  `[COLOR TABLE]`. Write the rest in `[NOTES]`, such as `Warp: Example Mill, Everyday Cotton 8/2, 110 Navy`. A
  person can read it there, but other programs will not know that it is about a yarn.

---

## The rules

1. **Ignore fields you do not know.** A later version may add some.
2. **Check what the schema cannot.** Every mill and color id used in the file should be listed in it, and
   no id should be used twice in the same list. Report any that are not right.
3. **Do not store anything personal**, such as what a weaver owns.

<div class="github-only" markdown="1">

---

© 2026 the WIF-Format contributors. Licensed under [CC BY 4.0](../../LICENSE).

</div>
