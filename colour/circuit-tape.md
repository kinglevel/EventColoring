# Circuit tape colours

Breakout legs are taped in colour so that the electrician can match leg n to the fixture without
reading. The same palette colours anything else that is numbered: universes, positions, multis.

## 1. Palettes

### Standard six (default; trade practice in Nordic and European rental)

| n | Colour | Hex |
|---|---|---|
| 1 | Red | `#E5322D` |
| 2 | Green | `#2DBE4E` |
| 3 | Blue | `#2F6BFF` |
| 4 | Cyan | `#22C7E6` |
| 5 | Magenta | `#E040C0` |
| 6 | Yellow | `#F5D000` |

This is the order shops tape 6-circuit breakouts in: the three primaries, then the three secondaries.
The secondaries come in the order cyan (opposite red), magenta (opposite green) and yellow (opposite blue).

### Resistor code (IEC 60062): for ranges beyond six, and for crews who already know it

| n | Colour | Hex |
|---|---|---|
| 1 | Brown | `#8B4513` |
| 2 | Red | `#E5322D` |
| 3 | Orange | `#FF8C00` |
| 4 | Yellow | `#F5D000` |
| 5 | Green | `#2DBE4E` |
| 6 | Blue | `#2F6BFF` |
| 7 | Violet | `#8E44AD` |
| 8 | Grey | `#8E8E93` |
| 9 | White | `#F2F2F7` |
| (0 / 10) | Black | `#1C1C1E` |

The resistor code starts at 1 = brown here. Black stands for 0 in IEC 60062, which no leg or
circuit number uses. A palette that needs a tenth colour MAY append black.

## 2. Rules

1. A show uses one palette. Leg n of every multicable carries palette colour n.
2. The palette MUST have at least as many colours as the largest connector in the show has
   circuits (6 for Harting/Socapex). Otherwise two legs of one breakout share a colour.
3. Tape goes on the breakout leg near the outlet. A matching dot MAY go on the fixture
   (`../spec/labels.md` §2).
4. Colour MUST be backed up by the leg number written or printed on the tape. Red/green and
   blue/violet look alike to colour-blind crew and under coloured stage light.
5. A spare leg keeps its colour.

## 3. Mapping values onto a palette

This is how software (and a person colouring a plot) turns a value into a colour.

- **Numbers map directly**: value n → colour n. After the last colour the palette starts over, so
  with six colours, 7 is red again. A fixture on circuit 4 is cyan even when the rig has no
  circuit 1. Formula: `colour[((n − 1) mod count + count) mod count]`.
- **Text values** (positions, circuit names, types) take the colours in natural sort order
  (`LX2` before `LX10`) and cycle.
- **No value** → neutral grey `#808080`.

## Software behaviour

- Palettes are editable: colours can be changed, reordered and added. The presets below can be
  loaded.
- A legend shows the swatch, the colour name and the count for each value. Selecting a swatch
  selects every fixture with that value.
- When a plot is coloured by an attribute, the fixture body takes the attribute colour. Status
  (matched, online, missing) moves to the ID plate, so both stay readable.

```json
{
  "tapePalettes": [
    { "id": "standard6", "name": "Tape: red · green · blue · cyan · magenta · yellow", "default": true,
      "colors": [
        { "n": 1, "name": "Red",     "hex": "#E5322D" },
        { "n": 2, "name": "Green",   "hex": "#2DBE4E" },
        { "n": 3, "name": "Blue",    "hex": "#2F6BFF" },
        { "n": 4, "name": "Cyan",    "hex": "#22C7E6" },
        { "n": 5, "name": "Magenta", "hex": "#E040C0" },
        { "n": 6, "name": "Yellow",  "hex": "#F5D000" } ] },
    { "id": "resistor", "name": "Resistor code: brown · red · orange · yellow …",
      "colors": [
        { "n": 1, "name": "Brown",  "hex": "#8B4513" },
        { "n": 2, "name": "Red",    "hex": "#E5322D" },
        { "n": 3, "name": "Orange", "hex": "#FF8C00" },
        { "n": 4, "name": "Yellow", "hex": "#F5D000" },
        { "n": 5, "name": "Green",  "hex": "#2DBE4E" },
        { "n": 6, "name": "Blue",   "hex": "#2F6BFF" },
        { "n": 7, "name": "Violet", "hex": "#8E44AD" },
        { "n": 8, "name": "Grey",   "hex": "#8E8E93" },
        { "n": 9, "name": "White",  "hex": "#F2F2F7" } ] }
  ],
  "noValue": "#808080",
  "numberMapping": "colors[((n - 1) % count + count) % count]",
  "textMapping": "naturalSort, cycle"
}
```
