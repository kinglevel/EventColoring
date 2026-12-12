# Cable and truss length bands

Rental shops tape coloured bands onto cables and truss so that a length can be read across a dark
stage, coiled or in a case. Unlike the circuit tape, the colour encodes a **measurement**, and the
systems in use are **additive**: a length is spelled as the bands that add up to it.

## 1. Spectra (metres) — default, Sweden

Named as the standard by Swedish rental houses.

| Band | Length |
|---|---|
| Green | 2 m |
| Brown | 2.5 m |
| Yellow | 3 m |
| White | 5 m |
| Red | 10 m |
| Blue | 20 m |

White + red = 15 m. Blue + white = 25 m. Blue + red = 30 m. Blue + blue = 40 m.

## 2. PRG (feet) — North America

| Band | Length |
|---|---|
| Red | 5 ft |
| Green | 10 ft |
| Blue | 15 ft |
| Brown | 20 ft |
| Purple | 25 ft |
| Orange | 50 ft |
| White | 75 ft |
| Yellow | 100 ft |

Additive above 100 ft: yellow + purple = 125 ft; yellow + yellow = 200 ft.

## 3. Rules

1. Bands go a few centimetres (2–3 in) in from each connector, at **both ends**, outside any text
   label.
2. A length is spelled **greedy, largest band first**: 25 m = blue + white, never red + red + white.
3. Bands of one length are applied in that order, largest band nearest the connector.
4. A length that the palette cannot spell exactly is spelled to the nearest length below, and the
   text label carries the real length.
5. A show (or shop) uses one length system. Metres and feet MUST NOT be mixed in one stock.
6. Truss is marked the same way, on one chord at each end.

## Software behaviour

- Length shown from a drawing comes from the cable's real parts (`20+20+20` → 60 m, three cables), not
  from a drawn polyline length.
- A pick list SHOULD count pieces per length and cable type, and show each length's bands.
- Length colours are their own palette. They MUST NOT reuse the circuit tape palette.

```json
{
  "lengthPalettes": [
    { "id": "spectra", "unit": "m", "default": true, "marks": [
      { "length": 2,   "name": "Green",  "hex": "#2DBE4E" },
      { "length": 2.5, "name": "Brown",  "hex": "#8B4513" },
      { "length": 3,   "name": "Yellow", "hex": "#F5D000" },
      { "length": 5,   "name": "White",  "hex": "#F2F2F7" },
      { "length": 10,  "name": "Red",    "hex": "#E5322D" },
      { "length": 20,  "name": "Blue",   "hex": "#2F6BFF" } ] },
    { "id": "prg", "unit": "ft", "marks": [
      { "length": 5,   "name": "Red",    "hex": "#E5322D" },
      { "length": 10,  "name": "Green",  "hex": "#2DBE4E" },
      { "length": 15,  "name": "Blue",   "hex": "#2F6BFF" },
      { "length": 20,  "name": "Brown",  "hex": "#8B4513" },
      { "length": 25,  "name": "Purple", "hex": "#8E44AD" },
      { "length": 50,  "name": "Orange", "hex": "#FF8C00" },
      { "length": 75,  "name": "White",  "hex": "#F2F2F7" },
      { "length": 100, "name": "Yellow", "hex": "#F5D000" } ] }
  ],
  "spelling": "greedy, largest first, round down"
}
```
