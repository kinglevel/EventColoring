# Power: phases, connectors and circuit limits

## 1. Circuit number → phase

On a three-phase multicable, legs are wired to phases in rotation:

> **phase(n) = L((n − 1) mod 3 + 1)**: legs 1 and 4 → L1, legs 2 and 5 → L2, legs 3 and 6 → L3.

1. This is the wiring of the common 6-circuit Harting and Socapex systems fed from three-phase
   distros. A tool MUST use it unless the connector preset says otherwise.
2. On a 3-circuit CEE breakout, leg n = Ln. *Assumed*: the breakout is labelled 1–3 = L1–L3.
3. 12-circuit systems (37-pin) continue the rotation: legs 7–12 → L1, L2, L3, L1, L2, L3.
4. A show that is fed single-phase sets every leg to L1.

**Balance**: a phase spread of (max − min) ÷ max above 20 % with at least 3 loaded circuits SHOULD
be warned about. *Assumed*: no authoritative limit was found.

## 2. Connector systems

| System | Circuits | Typical region | Pinout source |
|---|---|---|---|
| Harting 16 (DIN wiring) | 6 | SE, DE, Central Europe | L 1–6, N 9–14 |
| Harting 16 (Dutch wiring) | 6 | NL | Different pin map: MUST NOT be mated with DIN wiring |
| Harting 16 / 24, 8-circuit | 8 | DE rental | Outside DIN 15765, which limits multicore systems to 6 circuits |
| Socapex 19-pin | 6 | UK, US, AU, NO, touring | USITT RP-1 / ANSI E1.80 |
| Socapex 37-pin | 12 | Large touring | |
| CEE 16 A / 32 A 5-pin (IEC 60309) | 3 | Everywhere 230/400 V | |

One connector type wired two ways in the same show (DIN and Dutch Harting, or 6- and 8-circuit on
the same Harting shell) MUST be flagged. Mating them crosses phases and neutrals.

## 3. Circuit load limit

> **Limit per circuit = min(breaker A, cable A derated for all circuits loaded) × V**, compared with
> the load in **VA = W ÷ PF**.

1. Over 100 % MUST fail. Over the warning share (default 80 %) SHOULD warn.
2. Power factor defaults to **0.95** (*assumed*; LED drivers with active PFC run at 0.90–0.99).
3. A circuited fixture with no wattage MUST fail validation, because load cannot be judged.
4. Derating is with every core loaded, because on a show they are.

### Presets

| Preset | V | Breaker | Cable | Derated A | Circuits |
|---|---|---|---|---|---|
| **Sweden · Harting 16 · 6 ch · 2.5 mm²** (default) | 230 | 16 | 14×2.5 H07RN-F | 13 | 6 |
| Sweden · Socapex 19-pin · 6 ch · 2.5 mm² | 230 | 16 | 19×2.5 multicore | 11.5 | 6 |
| Sweden · CEE 16 A 3-phase · 3 ch | 230 | 16 | 5G2.5 | 16 | 3 |
| Central Europe · Harting 16 · 6 ch · 1.5 mm² | 230 | 16 | 14×1.5 H07RN-F | 9.5 | 6 |
| Harting 16 · 8 ch · 1.5 mm² | 230 | 10 | 18×1.5 H07RN-F | 8.5 | 8 |
| Harting 16 · 6 ch · Dutch wiring | 230 | 16 | 14×1.5 H07RN-F | 9.5 | 6 |
| CEE 32 A 3-phase · 3 ch | 230 | 32 | 5G6 | 32 | 3 |
| UK · Socapex 19-pin · 6 ch | 230 | 16 *assumed* | 2.5 mm² | 13 *assumed* | 6 |
| US · Socapex 19-pin · 6 ch · 120 V | 120 | 20 | 12 AWG SOOW | 16 | 6 |
| US · Socapex 19-pin · 6 ch · 208 V | 208 | 20 | 12 AWG SOOW | 16 | 6 |
| AU/NZ · Socapex 19-pin · 6 ch · 10 A | 230 | 10 | Socapex | 10 | 6 |
| Socapex 37-pin · 12 ch | 230 *assumed* | 16 *assumed* | 37-core | 10 *assumed* | 12 |

### Sources

- Harting derating: DIN VDE 0298-4 via Lapp table T12. H07RN-F in free air carries 19 A at
  1.5 mm² and 26 A at 2.5 mm². Grouping factors are 0.50 for 14 cores and 0.45 for 19 cores.
- Socapex in the US: NEC 520.44 derates 10–20 current-carrying conductors to 50 % (TMB tech data;
  ESTA *Protocol*, summer 2018).
- 19-pin connector types and marking: ANSI E1.80-2024.
- Harting pinouts: DIN wiring (L 1–6, N 9–14); the Dutch wiring comes from theater-technisch-lab.nl.

## Software behaviour

- Sum per circuit (circuit name + number), per multi (circuit name), and per phase.
- A show stores a full copy of its power system. Editing any number makes it *custom (from …)*,
  computed by comparing with the preset rather than stored as a flag.
- Overrides per multi (by circuit-name pattern) MAY use a different system: a CEE run on a
  Harting rig.

```json
{
  "phaseOf": "L(((n - 1) % 3) + 1)",
  "powerFactor": 0.95,
  "warnShare": 0.8,
  "phaseSpreadWarn": 0.2,
  "presets": [
    { "id": "se-harting16-6-2.5", "V": 230, "breakerA": 16, "cableA": 13,   "circuits": 6, "default": true },
    { "id": "se-soca19-6-2.5",    "V": 230, "breakerA": 16, "cableA": 11.5, "circuits": 6 },
    { "id": "se-cee16-3",         "V": 230, "breakerA": 16, "cableA": 16,   "circuits": 3 },
    { "id": "ce-harting16-6-1.5", "V": 230, "breakerA": 16, "cableA": 9.5,  "circuits": 6 },
    { "id": "harting16-8-1.5",    "V": 230, "breakerA": 10, "cableA": 8.5,  "circuits": 8 },
    { "id": "harting16-6-dutch",  "V": 230, "breakerA": 16, "cableA": 9.5,  "circuits": 6, "wiring": "dutch" },
    { "id": "cee32-3",            "V": 230, "breakerA": 32, "cableA": 32,   "circuits": 3 },
    { "id": "uk-soca19-6",        "V": 230, "breakerA": 16, "cableA": 13,   "circuits": 6, "assumed": ["breakerA", "cableA"] },
    { "id": "us-soca19-6-120",    "V": 120, "breakerA": 20, "cableA": 16,   "circuits": 6 },
    { "id": "us-soca19-6-208",    "V": 208, "breakerA": 20, "cableA": 16,   "circuits": 6 },
    { "id": "au-soca19-6-10",     "V": 230, "breakerA": 10, "cableA": 10,   "circuits": 6 },
    { "id": "soca37-12",          "V": 230, "breakerA": 16, "cableA": 10,   "circuits": 12, "assumed": ["V", "breakerA", "cableA"] }
  ]
}
```
