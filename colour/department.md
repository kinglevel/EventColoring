# Department and flightcase colours

Each crew department has a colour on its road cases, so the truck unloads straight to the right
place. **There is no fixed standard.** Rental houses differ, and some use the colours for
destinations (one per breakout room) instead of departments. A show therefore picks one set, and
software treats it as show data.

## 1. Departments

`lighting`, `rigging`, `video`, `audio`, `power` (power & data), `staging`, `sfx`, `scenic`,
`site`. Lenses such as *All*, *Venue* or *Other* are not crews and take no colour.

## 2. Sets

### Standard (default)

| Department | Colour | Hex |
|---|---|---|
| Lighting | Yellow | `#F2C200` |
| Audio | Blue | `#1E6FD9` |
| Video | Green | `#1FA35B` |
| Rigging | Red | `#D92D2D` |
| Power & data | Orange | `#F07C00` |
| Staging | Purple | `#7A4FD6` |
| SFX | Pink | `#D63CA0` |
| Scenic, Site | none until the show gives them one | |

The colours are picked to stay apart in light and dark. Rigging red and video green are a pair a
red/green colour-blind tech mixes up, so labels MUST carry the department name too.

### Example of a published rental-house scheme: Creative Technology (Nordics)

CT prints a coloured label per flightcase from a `#NN` code in the job or item group name
(Easyjob handbook, rev. 250502). The job's code colours the label's edge, the item group's code
colours the group name field, and one code alone fills the label. The colours are fixed, but each
project manager decides what they mean on a job.

| Code | Colour | Usually | Hex (sampled, approximate) |
|---|---|---|---|
| #00 | Red | Rigging | `#E53125` |
| #10 | Yellow | Lighting | `#FFFF60` |
| #20 | Magenta | Audio | `#BF27F7` |
| #30 | Cyan | Video | `#7CFFFF` |
| #50 | Green | IT | `#50AD5A` |
| #80 | Grey | Misc. | `#BFBFBF` |
| #90 | Blue | Power mains | `#306FB9` |
| #100 | Pink | Broadcast | `#F09FC9` |

On a show where the house supplies this scheme, load it whole rather than mixing it with the
standard set: CT audio magenta is close to the standard SFX pink.

## 3. Rules

1. A show uses one set. A colour means a department **or** a destination, never both.
2. Two departments MAY share a colour. Tools SHOULD point it out.
3. A case label MUST carry the department or destination as text, not the colour alone.

## Software behaviour

- Sets are keyed by department name, so a department added later survives a round trip through an
  older tool.
- A colour that isn't `#RRGGBB` is dropped on its own, rather than discarding the whole set.

```json
{
  "departmentSets": [
    { "id": "standard", "default": true, "colours": {
      "lighting": "#F2C200", "audio": "#1E6FD9", "video": "#1FA35B", "rigging": "#D92D2D",
      "power": "#F07C00", "staging": "#7A4FD6", "sfx": "#D63CA0" } },
    { "id": "creative-technology", "colours": {
      "rigging": "#E53125", "lighting": "#FFFF60", "audio": "#BF27F7", "video": "#7CFFFF",
      "power": "#306FB9" },
      "extraCodes": { "#50": { "name": "IT", "hex": "#50AD5A" }, "#80": { "name": "Misc.", "hex": "#BFBFBF" },
                      "#100": { "name": "Broadcast", "hex": "#F09FC9" } } }
  ]
}
```
