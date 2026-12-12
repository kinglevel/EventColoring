# Labels: what goes on tape, and where

A label is read in the dark, upside down, from a ladder or the floor. It carries the fewest
characters that identify the thing, in the same spelling that the drawing and console use.

## 1. General rules

1. Label text MUST be the exact spelling from the drawing: same case, same separators. `LX1.2`
   on the cable means `LX1.2` in the patch.
2. Labels SHOULD be printed (label printer, heat-shrink) on cables that stay in a rental stock, and
   MAY be handwritten on gaffer or paper tape for one show.
3. Minimum text height: 6 mm on fixtures read from the floor, 3 mm on connectors.
4. Labels on cables MUST be at **both ends**, a hand's width (≈ 10 cm) from the connector, so
   either end can be identified once it's plugged in.
5. Colour (tape) carries the number, text carries the name (§3). Colour alone MUST NOT be the only
   identification, because tape colours look different under coloured stage light and to
   colour-blind crew.

## 2. On the fixture

| What | Content | Placement |
|---|---|---|
| Fixture ID | `101` | Large, on the side facing the floor or the audience |
| Position / unit (optional) | `LX1/4` | Under the ID |
| Circuit (optional) | `LX1.2-3` | Near the power inlet |
| DMX address (optional, temporary) | `2.137` | Near the DMX input; remove after addressing, since the address lives in the fixture |

A tape dot in the fixture's circuit-leg colour (`../colour/circuit-tape.md`) MAY go next to the
power inlet, so the electrician can match the leg without reading.

## 3. On the multicable and breakout

| Part | Label | Colour |
|---|---|---|
| Multicable, both ends | Circuit name `LX1.2` | Length bands (`../colour/cable-length.md`) at both ends, further out than the label |
| Breakout head | Circuit name `LX1.2` | — |
| Breakout leg n | `n` (optionally `LX1.2-n`) | Tape colour n, near the outlet |
| Unused leg | `SPARE` plus its number | Its tape colour stays |
| Distro outlet feeding it | `LX1.2` | Phase/connector colour per `../colour/power-wiring.md` |

Writing a circuit name and leg on one line: `{circuitName}-{circuitNumber}` → `LX1.2-3`. A tool
MUST NOT use `.` for this join, because `.` already separates the position from the multi.

## 4. Data

| Part | Label | Colour |
|---|---|---|
| DMX/Ethernet line from node | `{node}-{port}` (`N3-P2`) or the universe (`U12`) | Universe colour (`../colour/power-wiring.md` §4), optional |
| Fixture at the head of a DMX line | `U12` | |
| Splitter output | `{splitter}-{out}` (`SPL1-4`) | |

## 5. On cases

A flightcase label carries the department colour (`../colour/department.md`), the contents, and the
destination (position or room). The colour is the department's or the destination's, as the show
decides. It MUST NOT mean both in one show.

## Software behaviour

Tools that print labels SHOULD:

- take every string from the same fields the drawing exports, never retyped;
- print the tape colour as a swatch and its name ("3 · Blue"), not the swatch alone;
- sort the print run in hanging order (`identity.md` §3.4), so the labels come out in the order the
  crew will stick them.

```json
{
  "templates": {
    "fixture":       "{fixtureId}",
    "fixtureLong":   "{fixtureId} {position}/{unitNumber}",
    "multicable":    "{circuitName}",
    "breakoutLeg":   "{circuitNumber}",
    "circuitInline": "{circuitName}-{circuitNumber}",
    "spare":         "SPARE {circuitNumber}",
    "dataLine":      "{node}-{port}"
  },
  "cableLabelDistanceMm": 100,
  "minTextHeightMm": { "fixture": 6, "connector": 3 }
}
```
