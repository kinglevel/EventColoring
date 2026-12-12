# Regional profiles

A profile is a whole rulebook: one pick sets the circuit style, unit-number scope, power preset,
palettes and phase colours. A show starts on a profile. Changing any rule afterwards makes it
*custom (from ‹profile›)*. That state is computed by comparing with the profile, not stored as a flag.

These are trade practice. Shops differ within every region.

| Profile | Circuit style | Unit scope | Unit direction | Power preset | Tape | Length | Phase colours |
|---|---|---|---|---|---|---|---|
| **Sweden** (default) | Position.Multi `LX1.1` | show | stage left → right | Harting 16 · 6 ch · 2.5 mm² | standard6 | Spectra (m) | IEC |
| Europe (CEE) | Position.Multi | show | stage left → right | Harting 16 · 6 ch · 2.5 mm² | standard6 | Spectra (m) | IEC |
| Netherlands | Position.Multi | show | stage left → right | Harting 16 · Dutch wiring | standard6 | Spectra (m) | IEC |
| Central Europe / DE | Zug `Z3.2` | show | stage left → right | Harting 16 · 6 ch · 1.5 mm² | standard6 | Spectra (m) | IEC |
| UK | Lettered multi `A` | position | stage left → right | Socapex 19 · 6 ch (UK) | standard6 | Spectra (m) | IEC (old venues: UK-old) |
| US | Mult `MULT-A` | position (RP-2) | stage left → right | Socapex 19 · 6 ch · 120 V | standard6 | PRG (ft) | US 208 |
| AU / NZ | Position.Multi | show | stage left → right | Socapex 19 · 6 ch · 10 A | standard6 | Spectra (m) | AU/NZ |

Every profile requires **position, unit number, circuit name and circuit number**. Purpose is
optional.

```json
{
  "profiles": [
    { "id": "se", "name": "Sweden", "default": true,
      "circuitStyle": "position.multi", "unitScope": "show", "power": "se-harting16-6-2.5",
      "tape": "standard6", "length": "spectra", "phase": "iec", "departments": "standard",
      "required": ["position", "unitNumber", "circuitName", "circuitNumber"] },
    { "id": "eu", "name": "Europe (CEE)",
      "circuitStyle": "position.multi", "unitScope": "show", "power": "se-harting16-6-2.5",
      "tape": "standard6", "length": "spectra", "phase": "iec", "departments": "standard",
      "required": ["position", "unitNumber", "circuitName", "circuitNumber"] },
    { "id": "nl", "name": "Netherlands",
      "circuitStyle": "position.multi", "unitScope": "show", "power": "harting16-6-dutch",
      "tape": "standard6", "length": "spectra", "phase": "iec", "departments": "standard",
      "required": ["position", "unitNumber", "circuitName", "circuitNumber"] },
    { "id": "de", "name": "Central Europe / DE",
      "circuitStyle": "zug", "unitScope": "show", "power": "ce-harting16-6-1.5",
      "tape": "standard6", "length": "spectra", "phase": "iec", "departments": "standard",
      "required": ["position", "unitNumber", "circuitName", "circuitNumber"] },
    { "id": "uk", "name": "UK",
      "circuitStyle": "lettered", "unitScope": "position", "power": "uk-soca19-6",
      "tape": "standard6", "length": "spectra", "phase": "iec", "departments": "standard",
      "required": ["position", "unitNumber", "circuitName", "circuitNumber"] },
    { "id": "us", "name": "US",
      "circuitStyle": "mult", "unitScope": "position", "power": "us-soca19-6-120",
      "tape": "standard6", "length": "prg", "phase": "us-208", "departments": "standard",
      "required": ["position", "unitNumber", "circuitName", "circuitNumber"] },
    { "id": "au", "name": "AU / NZ",
      "circuitStyle": "position.multi", "unitScope": "show", "power": "au-soca19-6-10",
      "tape": "standard6", "length": "spectra", "phase": "au-nz", "departments": "standard",
      "required": ["position", "unitNumber", "circuitName", "circuitNumber"] }
  ]
}
```
