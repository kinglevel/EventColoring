# Software: where each field lives

The same fixture appears in the drawing, the 3D exchange file, the paperwork, the console and the
fixture's own memory. This table is the mapping a conforming tool uses.

## 1. Field map

| This spec | MVR 1.6 | Vectorworks Spotlight | Lightwright | grandMA3 | ETC Eos | RDM (E1.20) |
|---|---|---|---|---|---|---|
| Fixture ID | `Fixture/FixtureID` | *Channel* | Channel | Fixture ID (FID) | Channel | — (written into `DEVICE_LABEL`) |
| Unit number | `Fixture/UnitNumber` (0 = none) | *Unit Number* | Unit# | — (user field) | — | `DEVICE_UNIT_NUMBER` (E1.37-5) |
| Position | `Fixture/Position` → AUXData `Position` (by name) | *Position* | Position | Layer / Class (by convention) | — | — |
| Fixture type | `GDTFSpec` + `GDTFMode` | *GDTF Fixture* / *Fixture Mode* | Instrument Type | Fixture type | Fixture type | `DEVICE_MODEL_DESCRIPTION` |
| DMX address | `Addresses/Address` (absolute or `u.a`, break 0-based) | *Universe/Address* | Address | Patch | Address | `DMX_START_ADDRESS` |
| Circuit name | — (proposed, PR #326) | *Circuit Name* | Circuit Name | — | — | — |
| Circuit number | — (proposed, PR #326) | *Circuit Number* | Circuit# | — | — | — |
| Purpose | `Function` | *Purpose* | Purpose | — | — | — |
| Unique ID | `Fixture uuid` | `__UID` (not the MVR uuid, not guaranteed unique) | Lightwright ID | Fixture GUID | — | UID |

*Note*: Vectorworks' column called **"Fixture ID"** is the instrument type name ("Martin Mac Aura
XB"), not a number. The number is *Channel*. Vectorworks maps Channel → MVR `FixtureID` and
Unit Number → MVR `UnitNumber`.

## 2. Precedence

1. **The 3D exchange file (MVR) wins** for everything it carries: identity, type, mode, address,
   fixture ID, unit number, position, geometry.
2. Drawing exports (Vectorworks *Export Lighting Device Data*, Lightwright XML) add what MVR lacks:
   circuits, purpose, dimmer, breaker, user fields. They never override the MVR, even when they are
   newer.
3. When MVR carries a field (circuits once PR #326 or a successor lands, `Function` for purpose),
   the MVR value takes over and the export becomes optional.
4. What the fixture answers over RDM is the **as-built** state. Disagreements between the patch and
   RDM are reported for a person to resolve. Neither side is silently overwritten.

## 3. Joining a drawing export to the 3D file

1. Join by fixture ID (export *Channel* ↔ MVR `FixtureID`). When every Channel is 0 (an unpatched
   drawing), join by unit number.
2. A key that matches two fixtures, or two rows that claim one fixture, MUST match nothing. These
   rows are listed as unmatched.
3. An export never creates fixtures.
4. Keep every column verbatim (units, decimal comma), so user-added fields arrive without a code
   change.

### Vectorworks TXT export facts

- Tab-separated UTF-8 with CR line endings (classic Mac). LF and CRLF also occur. There is no
  quoting.
- A header row is an export *option* ("Export field names as first record"). Without it, parsing by
  name is impossible, and the file SHOULD be refused with that hint.
- Numbers follow the document units and the OS locale (`-3,352`, `6,53 kg`).
- Empty is written `-`.
- Position objects in the MVR get new UUIDs on every export, so positions MUST be keyed by name.

## 4. Consoles

- Patch the console with **Fixture ID = this spec's fixture ID**. On grandMA3, also set the CID
  (Channel ID) only if the show uses one; keep it the same number.
- Group by type block (`101 Thru 124`) and by position (from the MVR layer or class).
- The position and circuit MAY be put into user fields or the fixture name (`101 LX1/4`). That
  name SHOULD match the RDM label.

## 5. Colours in software

- The tape palette, length palette and department colours are **per show** (`../profiles.md`). Tools
  MUST NOT hard-code them.
- "Colour by" (circuit number, circuit name, position, universe, type, any column) maps numbers
  directly onto the palette and text in natural sort order (`../colour/circuit-tape.md` §3).
- Always print the colour's name with its swatch.
