# Power and data colours: conductors, connectors, lines

Unlike the other colours in this repo, conductor and connector colours are **set by standards and
wiring regulations**. Tape and labels MUST NOT contradict them. A breakout tape colour never
overrides a conductor colour.

## 1. Phase-conductor colours

| Region / standard | L1 | L2 | L3 | N | PE |
|---|---|---|---|---|---|
| **EU harmonised (IEC 60445 / HD 308 S2)**: SE, Nordics, EU, UK since 2004 | Brown | Black | Grey | Blue | Green-yellow |
| UK before 2004 (BS 7671 old) | Red | Yellow | Blue | Black | Green-yellow |
| US 208Y/120 V (common practice; the NEC only fixes N and ground) | Black | Red | Blue | White (or grey) | Green (or bare) |
| US 480Y/277 V (common practice) | Brown | Orange | Yellow | Grey (or white) | Green |
| Canada (CEC) | Red | Black | Blue | White | Green |
| AU/NZ (AS/NZS 3000) | Red | White | Blue | Black | Green-yellow |

**Single-conductor feeder (Powerlock, Cam-Lok)**: the connector body is coloured to its conductor.
In IEC regions that is brown, black, grey, blue and green-yellow. In US entertainment practice it is
black, red, blue, white and green (NEC 520.53 requires connectors to be identified by phase).

**Old installations**: a venue wired before harmonisation may still carry the old colours. Always
treat colours as an identification aid, and confirm with a measurement before connecting.

### Phase colours in software

When a plot or report colours by phase, it SHOULD use the profile's L1/L2/L3 conductor colours.
Grey and black are drawn with a light outline so they stay visible on a dark background.

## 2. CEE connector colours (IEC 60309)

| Colour | Voltage (50–60 Hz) |
|---|---|
| Violet | 20–25 V / 40–50 V |
| Yellow | 100–130 V (110 V site power) |
| **Blue** | **200–250 V** (single phase, 230 V) |
| **Red** | **380–480 V** (three phase, 400 V) |
| Black | 500–690 V |
| Green | > 60 Hz up to 500 Hz |
| Grey | Special / separate isolating transformer |

The connector's earth-pin position (clock-hour) also encodes the voltage. Colour and pin position
agree on a correct connector.

## 3. Multicable connectors

ANSI E1.80-2024 requires 19-pin connectors to be marked with their voltage and type. No standard
sets a colour for Harting or Socapex shells. A shop that marks voltage by colour SHOULD follow the
IEC 60309 scheme above (blue 230 V, yellow 110 V).

## 4. Data lines (trade practice, no standard)

| Item | Recommended colour |
|---|---|
| DMX universe tape | The circuit tape palette by universe number (`circuit-tape.md` §3): U1 red, U2 green … U7 red again |
| DMX cable jacket | Black (5-pin XLR). Purple or blue jackets MAY mark DMX in shops that also stock audio XLR |
| Ethernet (show network) | Shop choice. Primary and secondary networks MUST differ in colour (e.g. primary blue, secondary red) |
| Fibre | Per IEC: OS2 single-mode yellow, OM3/OM4 multimode aqua or violet |
| LED wall data runs | The circuit tape palette by data-line number, same as universes |

## Software behaviour

```json
{
  "phaseColours": {
    "iec":      { "L1": "#8B4513", "L2": "#1C1C1E", "L3": "#8E8E93", "N": "#2F6BFF", "PE": "#9ACD32" },
    "uk-old":   { "L1": "#E5322D", "L2": "#F5D000", "L3": "#2F6BFF", "N": "#1C1C1E", "PE": "#9ACD32" },
    "us-208":   { "L1": "#1C1C1E", "L2": "#E5322D", "L3": "#2F6BFF", "N": "#F2F2F7", "PE": "#2DBE4E" },
    "us-480":   { "L1": "#8B4513", "L2": "#FF8C00", "L3": "#F5D000", "N": "#8E8E93", "PE": "#2DBE4E" },
    "ca":       { "L1": "#E5322D", "L2": "#1C1C1E", "L3": "#2F6BFF", "N": "#F2F2F7", "PE": "#2DBE4E" },
    "au-nz":    { "L1": "#E5322D", "L2": "#F2F2F7", "L3": "#2F6BFF", "N": "#1C1C1E", "PE": "#9ACD32" }
  },
  "ceeColours": {
    "violet": "20-25V / 40-50V", "yellow": "100-130V", "blue": "200-250V",
    "red": "380-480V", "black": "500-690V", "green": ">60Hz-500Hz", "grey": "special"
  },
  "universeColours": "tapePalette by universe number"
}
```

The PE value `#9ACD32` stands in for green-yellow stripes. Draw it striped wherever stripes can be
drawn.
