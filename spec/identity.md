# Identity: fixture ID, unit number and position

A fixture has three human-facing identifiers. Each one answers a different person's question:

| Identifier | Who asks | Question | Example |
|---|---|---|---|
| **Fixture ID** | Programmer | "What do I type to select it?" | `101` |
| **Position + unit number** | Rigger, electrician | "Which one on the truss is it?" | `LX1` unit `4` |
| **DMX address** | Whoever addresses the fixture | "What does it listen to?" | `2.137` |

The **fixture ID is the primary key** that people use. Software keeps its own unique ID (an MVR
fixture UUID, an RDM UID) underneath, but that ID never appears on tape.

## 1. Fixture ID

### Rules

1. A fixture ID MUST be a whole number ≥ 1.
2. A fixture ID MUST be unique in the show. The one exception is multipatch (§4).
3. Fixture IDs SHOULD be allocated in **blocks by fixture type**, in hundreds or thousands. This is
   trade practice; the console then groups by type with a single range.
   - `101–124` for 24 spots, `201–216` for 16 washes, `301–340` for 40 bars.
   - A rig with more than 99 of one type uses the next block (`101–199`, then `1001–…`), or moves to
     thousands (`1001–1240`).
4. Within a type block, IDs SHOULD run in **hanging order**. Position order comes first (§3.3), then
   the unit number within each position. The tape then reads in sequence along each truss.
5. An alternative block scheme by position (`101–112` on LX1, `201–212` on LX2) MAY be used. A show
   MUST NOT mix the two schemes.
6. Gaps are allowed. A fixture ID MUST NOT be reused for a different fixture during a show's
   lifetime, because a reused number breaks console palettes and the paperwork.
7. Fixture IDs MUST NOT carry leading zeros (`0101`) or letters (`101a`). Software MAY display
   them padded.

### Where it is written

- On the fixture, on a label readable from the floor (`labels.md` §2).
- Into the fixture's own RDM device label (§5), where the fixture supports it.
- In the drawing (Vectorworks *Channel*), in the MVR (`FixtureID`) and in the console (Fixture ID /
  Channel).

## 2. Unit number

### Rules

1. A unit number MUST be a whole number ≥ 1.
2. Its **scope** depends on the profile (`profiles.md`):
   - **show scope** (Sweden, Europe/CEE, NL, AU/NZ, DE): unique across the whole show;
   - **position scope** (UK, US; USITT RP-2): unique only within a position, so the full name is
     the position and the unit (`LX1 / 4`).
3. Units are numbered in this order (trade practice, following the approach of USITT RP-2):
   - **horizontal positions** (truss, pipe, FOH bridge): stage left to stage right, seen from the
     stage looking at the audience. *US/UK convention.* Some Nordic shops number from the
     audience's left (house left). The profile states which one applies, and the plot MUST show an
     arrow for unit 1;
   - **vertical positions** (booms, ladders, towers): top to bottom;
   - **side positions** (SL/SR trusses, sidelight pipes): downstage to upstage;
   - **floor zones**: downstage to upstage, then stage left to stage right.
4. Every physical unit carries its own unit number. Cells of one multi-cell fixture share the unit's
   number.

## 3. Position names

### Rules

1. A position name MUST NOT contain whitespace, commas or periods (`.` separates the position from
   the multi in circuit names, see `circuits.md`). Use `-` instead: `TRUSS-1`, not `Truss 1`.
2. Position names SHOULD be upper case, 2–12 characters, starting with a letter.
3. Recommended names (trade practice):

| Kind | Name | Notes |
|---|---|---|
| Overhead electrics / trusses, downstage first | `LX1`, `LX2`, … | UK/EU; US uses `1E`, `2E` (*1st Electric*) |
| Front of house | `FOH`, `FOH1`, `FOH2` | Bridges, balcony rail: `BAL` |
| Side trusses / ladders | `SL1`, `SR1`, … | Downstage first |
| Booms | `SLB1`, `SRB1` | or `BOOM-SL1` |
| Floor | `FLOOR`, `FL-SL`, `FL-SR`, `FL-US` | |
| Towers | `TWR-SL1`, `TWR-SR1` | |
| Pods / pods-on-truss | `POD1` … | |
| Upstage / cyc | `US`, `CYC` | |

4. Position order (used to sort IDs and reports): FOH positions first, then overhead from
   downstage to upstage, then sides SL before SR from downstage to upstage, then floor.

## 4. Multipatch

A multipatch fixture is one console fixture driven at several DMX addresses: twins, a mirrored wing.

1. Children MAY share the parent's fixture ID. Software MUST treat them as separate fixtures for
   everything physical.
2. Every child MUST have its own unit number, its own circuit and its own DMX address. A child
   MUST NOT inherit the parent's circuit, because each physical unit has its own feed.
3. Duplicate-fixture-ID checks MUST exclude multipatch children.

## 5. The label written into the fixture (RDM)

ANSI E1.20 `DEVICE_LABEL` holds up to 32 bytes of ASCII.

1. The written label SHOULD be the fixture ID, optionally followed by a space and the position and
   unit: `101`, or `101 LX1/4`.
2. Text MUST be transliterated to ASCII before writing (`Å → A`, `ö → o`) and cut to 32 bytes.
3. Some fixtures store fewer characters, or no label at all. Software MUST read the label back. When
   the read-back is a prefix of the written text, the shorter length becomes the limit for that
   fixture type. When the read-back is unrelated to what was written, label writing for that type
   stops. It MUST NOT be reported as an error on every write.

## Software behaviour

- Keep the fixture ID, unit number and position as separate fields. Never parse one out of another.
- The join between a drawing export and a 3D file is by fixture ID (or by unit number when the
  drawing is unpatched and every ID is 0). A key that matches two fixtures MUST match nothing. It is
  listed as unmatched and never guessed.
- Sorting is natural sort: `LX2` before `LX10`.
- Offer "next fixture" suggestions as the next ID in hanging order of the same type, not just +1.

```json
{
  "fixtureId":  { "type": "integer", "minimum": 1, "unique": "show", "multipatchShares": true },
  "unitNumber": { "type": "integer", "minimum": 1, "unique": ["show", "position"] },
  "position":   { "pattern": "^[A-Z][A-Z0-9-]{1,11}$", "forbidden": ["whitespace", ",", "."] },
  "deviceLabel":{ "encoding": "ascii", "maxBytes": 32, "template": "{fixtureId}" }
}
```
