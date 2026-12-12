# EventColoring

**A specification for numbering, labelling and colour-coding event rigs: fixtures, circuits,
multicables, power and cases. It covers both the tape on the truss and the fields in the software.**

Every event crew numbers fixtures, names circuits and tapes breakouts. Almost nobody writes down
how. This repo does: it records trade practice as normative rules that a crew can follow with a
label printer and that software can implement and validate. The goal is for the drawing, the console,
the patch sheet and the tape on the cable to say the same thing.

Swedish practice is the default profile. EU, UK, US and AU/NZ practice are alternative profiles.

## Specs

| Spec | What it covers |
|---|---|
| [spec/identity.md](spec/identity.md) | Fixture ID, unit number, position names, multipatch, the label written into a fixture |
| [spec/circuits.md](spec/circuits.md) | Circuit name and circuit number, the rules every name follows, label styles per region |
| [spec/power.md](spec/power.md) | Circuit-to-phase mapping, connector systems, per-circuit load limits, presets |
| [spec/labels.md](spec/labels.md) | What goes on physical tape and printed labels, and where |
| [spec/software.md](spec/software.md) | How the data maps onto MVR, GDTF, Vectorworks, Lightwright, consoles and RDM |
| [spec/validation.md](spec/validation.md) | The checks a conforming tool runs before a drawing leaves the office |
| [colour/circuit-tape.md](colour/circuit-tape.md) | Tape colours for multicable breakouts and other numbered things |
| [colour/cable-length.md](colour/cable-length.md) | Length bands on cables and truss (Spectra, PRG) |
| [colour/department.md](colour/department.md) | Department and flightcase colours |
| [colour/power-wiring.md](colour/power-wiring.md) | Phase-conductor colours, CEE connector colours, data-line colours |
| [profiles.md](profiles.md) | Regional profiles: one choice that sets every convention above |

## Conventions used in these documents

- **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** are used as in
  [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119). Anything else is explanation.
- **Trade practice** marks a convention that crews and rental houses follow but that no published
  standard defines. Most of this repo is trade practice. Where a standard exists, it is cited.
- **Assumed** marks a value chosen because no authoritative source was found. Tools SHOULD let users
  override assumed values.
- Fenced `json` blocks are machine-readable and normative. Software SHOULD copy them verbatim rather
  than re-typing tables. Colours are `#RRGGBB` sRGB screen approximations of the physical tape or
  paint. They are not print or Pantone references.
- Each spec has two layers. The **rules** describe the convention itself, for crews and for any
  software. The **software behaviour** section says how a conforming tool implements it.

## Terminology

| Term | Meaning |
|---|---|
| **Fixture** | One physical, separately powered and addressed lighting or effects unit |
| **Fixture ID** | The number the operator types on the console to select the fixture (Vectorworks: *Channel*, MVR: `FixtureID`) |
| **Unit number** | The number of the fixture within its position (or within the show, depending on profile) |
| **Position** | A named hanging location: a truss, pipe, boom, ladder or floor zone (`LX1`, `FOH`, `SL-BOOM-2`) |
| **Multicable** (*multi*, *mult*, *Socapex run*, *Harting*) | One cable carrying several power circuits |
| **Breakout** (*spider*, *fan-out*, *Lampenspinne*) | The tail that splits a multicable into single outlets |
| **Circuit name** | The name of the multicable or distribution outlet a fixture is fed from (`LX1.2`) |
| **Circuit number** | The way within that multicable: 1–6 for a 6-circuit multi |
| **Tape colour** | The colour marking a breakout leg, a universe or another numbered thing |

## Status

Draft 0.1, December 2026. The conventions come from working rigs, real Vectorworks and MVR files,
rental-house documents and the standards cited in each file. Contributions SHOULD add a source.
