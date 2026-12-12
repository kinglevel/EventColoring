# Validation: checks before a drawing leaves the office

A conforming tool checks the show data (3D file, drawing export, rules) the way a lighting
department checks a drawing before it goes to the shop. The checks never look at what answers on
the DMX line; that is reconciliation, a separate step.

## Principles

1. **Missing data is a failure**, never a warning or a silent skip.
2. **"All clear" means every rule ran.** A rule that cannot run (no export, a custom regex that
   does not compile) is listed under *Not checked*.
3. Rules are **per show** and shared by everyone on it. A regional profile (`../profiles.md`) sets
   them all with one pick. Changing any rule afterwards makes them *custom (from profile)*.
4. Every failure offers a fix where one exists.

## Checks

### Identity (`identity.md`)

| Check | Result |
|---|---|
| Fixture ID missing, < 1 or not a whole number | fail |
| Duplicate fixture ID (multipatch children excluded) | fail |
| Duplicate unit number in the profile's scope (show or position) | fail |
| Position missing | fail (required by default) |
| Position with whitespace, comma or period | fail; fix: replace with `-` |

### Patch

| Check | Result |
|---|---|
| No DMX address, no fixture profile (GDTF), or a mode the profile lacks | fail |
| Every DMX break: universe ≥ 1, address 1–512, address + footprint − 1 ≤ 512 | fail |
| Overlapping footprints, reported as one cluster (A 1–20, B 5–8, C 10–12 is one finding) | fail |
| Footprint is taken from the profile's mode, never from a typed channel count; unknown counts as 1 for overlaps | — |

### Circuits (`circuits.md`)

| Check | Result |
|---|---|
| Circuit name or number missing (required by default) | fail |
| Baseline character rules | fail; fix: cleaned name |
| Circuit number `0`, non-numeric | fail |
| Circuit number with a leading zero | warning |
| Names that differ only by case | warning |
| Name off the show's style | fail; fix: first accepted suggestion |
| Position prefix ≠ position | warning |
| Circuit number > connector circuits | fail |
| Same circuit (name + number) on more than one fixture | warning: allowed for daisy-chained fixtures, so judge it by load |

### Power (`power.md`)

| Check | Result |
|---|---|
| Circuited fixture without wattage | fail |
| Circuit load > 100 % of limit | fail |
| Circuit load > warning share (80 %) | warning |
| Phase spread > 20 % with ≥ 3 loaded circuits | warning |
| One connector type wired two ways in the show | warning |

### Colour (`../colour/`)

| Check | Result |
|---|---|
| Palette with fewer colours than the highest circuit number in the show (legs would share a colour on one multi) | warning |
| Two adjacent palette entries a colour-blind viewer cannot tell apart (red/green, blue/purple) without names printed | warning |
| Department colours shared by two crews | hint (allowed: cases share colours) |
