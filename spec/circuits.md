# Circuits: circuit name and circuit number

A fixture's circuit says where its power comes from. It is two fields:

- **Circuit name**: the multicable, distro outlet or dimmer the fixture is fed from (`LX1.2`).
- **Circuit number**: the way inside it (`1`–`6` on a 6-circuit multi).

`LX1.2` / `3` reads as "position LX1, its second multicable, leg 3". The tape on leg 3 is blue
(`../colour/circuit-tape.md`).

**No published standard defines circuit label formats.** ANSI E1.80-2024 requires the *connector* to
be marked with voltage and type. USITT RP-1 is the 19-pin pinout. USITT RP-2 (2006) numbers positions
and units but leaves circuits optional. DIN 15765 and BS 7909 cover multicore systems, not labels.
The ABTT, VPLT and STTF publish nothing on labels. Everything below is trade practice, apart from the
baseline (§1), which follows the circuit proposal for MVR
([mvrdevelopment/spec PR #326](https://github.com/mvrdevelopment/spec/pull/326)).

## 1. Baseline: rules every circuit name follows

These apply whatever the style.

1. A circuit name MUST NOT contain whitespace of any kind (including NBSP), commas, or invisible
   characters (U+200B–U+200D, U+2060, U+FEFF). The fix: replace spaces and commas with `-` and
   remove invisible characters.
2. A circuit number MUST be a whole number ≥ 1. `0` and `3a` are invalid. A leading zero (`03`)
   SHOULD be written without it (`3`).
3. Circuit names are **case-sensitive** after trimming: `lx1.1` and `LX1.1` are different
   circuits. Tools SHOULD warn when two names differ only by case.
4. The circuit number MUST NOT exceed the number of circuits the connector carries
   (`power.md` §2).
5. Every physical unit has its own circuit. Multipatch children do not inherit their parent's.
6. Not every fixture has a circuit. Battery fixtures, pixel tubes fed from a driver, and fixtures
   on a local outlet leave both fields empty. `-`, `None` and `N/A` count as empty.

## 2. Styles

A show uses exactly one style. A name that does not match the show's style fails validation.

| Style | Pattern (whole name) | Example | Profile |
|---|---|---|---|
| **Position.Multi** (default) | `^[^\s,.]+\.[0-9]+$`, prefix = Position | `LX1.1` / 3 | Sweden, Europe, NL, AU/NZ |
| Position:Multi | `^[^\s,:]+:[0-9]+$`, prefix = Position | `LX1:1` / 3 | Variant seen in Vectorworks drawings |
| Position.Multi strict | `^[A-Z]{1,3}[0-9]{1,3}\.[0-9]{1,3}$` | `AB12.3` / 4 | House style for strict shops |
| Lettered multi | `^[A-Z]{1,2}[0-9]{0,2}$` | `A` / 3 | UK |
| Bar socket | `^(LX[0-9]+\|FOH[A-Z0-9]*)[./-][0-9]+$` | `LX1.3` | UK theatre (permanent IWBs) |
| Mult | `^(MULT\|M)-?[A-Z0-9]+$` | `MULT-A` / 4 | US |
| House circuit number | `^[0-9]{1,4}$` | `101` | US theatre (permanent circuits) |
| Zug | `^(ZUG\|Z)?[0-9]+([./-][0-9]+)?$` | `Z3.2` | DE/AT/CH, DK/FR rental |
| Rack / distro + outlet | `^[A-Za-z]{1,6}-?[0-9]{1,4}$` | `DIM-1` / 12 | Dimmer racks, PDUs |
| Custom | the show's own regex | | It MUST compile; otherwise the check is *not checked* |

### Position-prefixed styles

For Position.Multi and Position:Multi, the prefix SHOULD equal the fixture's position. A different
prefix is a **warning**, not a failure (a multi may be run from the next truss). A position with
spaces is compared in its cleaned form: `Truss 1` matches `Truss-1.2`.

### Numbering the multis on a position

1. Multis on a position are numbered from 1, in the same direction as the unit numbers
   (`identity.md` §2.3).
2. Within a multi, legs run 1…n in the same direction, so tape colours repeat in a fixed order
   along the truss.
3. Spare legs keep their number. The spare is labelled `SPARE` (`labels.md` §3), not renumbered.

## 3. Fix suggestions

When a name fails its style, a tool SHOULD offer the first of these that the style accepts:

1. the cleaned name (baseline rule 1);
2. the cleaned name in upper case;
3. the cleaned name with `O` next to a digit read as `0` (`LXO1.1` → `LX01.1`).

## 4. Dimmers, breakers and ports

Vectorworks and Lightwright carry more fields beside the circuit. When present, they SHOULD be kept
verbatim:

| Field | Meaning | Example |
|---|---|---|
| Dimmer | Dimmer or relay channel | `A12` |
| Breaker ID | Breaker in the distro | `PD1-B7` |
| Port ID | Data port the fixture hangs on | `N3-P2` |
| Purpose | Design function | `Key SL` |

## Software behaviour

- Circuits come from the drawing (Vectorworks *Circuit Name* / *Circuit Number*) until MVR carries
  them. They are additional data, joined by fixture ID, and never override what the 3D file says.
- The rules sheet SHOULD show how many of the show's circuit names each style accepts. That makes
  picking the right style obvious.
- "Group by circuit" in a patch list sorts by circuit name (natural sort), then by circuit number.

```json
{
  "baseline": {
    "nameForbidden": "[\\s,\\u200B-\\u200D\\u2060\\uFEFF]",
    "numberPattern": "^[1-9][0-9]*$",
    "empty": ["", "-", "None", "N/A"],
    "caseSensitive": true
  },
  "styles": [
    { "id": "position.multi",        "pattern": "^[^\\s,.]+\\.[0-9]+$",  "prefixIsPosition": true,  "example": "LX1.1" },
    { "id": "position:multi",        "pattern": "^[^\\s,:]+:[0-9]+$",    "prefixIsPosition": true,  "example": "LX1:1" },
    { "id": "position.multi.strict", "pattern": "^[A-Z]{1,3}[0-9]{1,3}\\.[0-9]{1,3}$",              "example": "AB12.3" },
    { "id": "lettered",              "pattern": "^[A-Z]{1,2}[0-9]{0,2}$",                           "example": "A" },
    { "id": "bar-socket",            "pattern": "^(LX[0-9]+|FOH[A-Z0-9]*)[./-][0-9]+$",             "example": "LX1.3" },
    { "id": "mult",                  "pattern": "^(MULT|M)-?[A-Z0-9]+$",                            "example": "MULT-A" },
    { "id": "house-circuit",         "pattern": "^[0-9]{1,4}$",                                     "example": "101" },
    { "id": "zug",                   "pattern": "^(ZUG|Z)?[0-9]+([./-][0-9]+)?$",                   "example": "Z3.2" },
    { "id": "rack-outlet",           "pattern": "^[A-Za-z]{1,6}-?[0-9]{1,4}$",                      "example": "DIM-1" }
  ]
}
```
