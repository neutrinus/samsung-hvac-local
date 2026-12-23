# Home Assistant card: live refrigerant circuit

Draws an outdoor unit with one (single split) to four (multi-split) indoor units as a schematic:
compressor, four-way valve, outdoor coil, expansion valves, pipes and rooms, each with its
measurement. Flow direction and colours follow the four-way valve (heating, cooling, defrosting).
Click a value for its history, or a room for its thermostat. On narrow screens the card switches to
a tall layout.

Only what the system reports is drawn: a single split without port sensors gets plain pipes, and a
sensor that never has a value is left out. Values of disabled entities show a dash, with a list of
those entities below the drawing.

| System | State |
|--------|-------|
| Non-NASA multi-split and single split (`units/*-non-nasa.yaml`) | Tested in Home Assistant with simulated devices |
| NASA (`units/indoor.yaml`, `units/outdoor.yaml`) | Should work with fewer values; tested with a few simulated entities only |

## Install

**Through the Marketplace** (Home Assistant 2026.11 or newer, formerly HACS)

1. *Settings → Marketplace → Add from link*: `https://github.com/neutrinus/samsung-hvac-local`,
   type *Dashboard*. Home Assistant asks you to connect GitHub the first time. In HACS on older
   versions: *⋮ → Custom repositories*.
2. Install *Samsung HVAC Local Card*. The dashboard resource is added for you, and new versions show up as
   updates. The bridge firmware is not part of this: that comes through ESPHome.

**By hand**: copy [`dist/samsung-hvac-card.js`](../dist/samsung-hvac-card.js) to `/config/www/` and add
the resource `/local/samsung-hvac-card.js?v=1` (type *JavaScript module*) at
`/config/lovelace/resources`. Raise the number after `v=` with every new version. When you switch to the
Marketplace, delete this file and resource.

Then add a *Manual* card, best in a view of type *Panel (single card)*:

```yaml
type: custom:samsung-hvac-card
title: Air conditioning
outdoor: Outdoor unit
rooms: # device names in the order of the ports, A first; one name for a single split
  - Living
  - Bedroom
```

The card finds the entities by device, so renamed entity ids do not matter.

| Option | |
|--------|---|
| `outdoor` | Device name of the outdoor unit (required) |
| `rooms` | Device names of 1 to 4 indoor units, port A first (required). An entry can also be `{device: …, name: …}` to show another name |
| `title`, `model` | Texts in the header and under "Outdoor unit" |
| `layout` | `auto` (default), `wide` or `tall` |
| `language` | `en` or `pl`; default: the language of Home Assistant |
| `hints` | `false` hides the list of disabled entities below the drawing |
| `entities` | Overrides, e.g. `power: sensor.my_meter`. Keys: see `OUTDOOR` in the source; in a room entry, see `INDOOR` |

## What is measured and what is not

- The numbers are the bridge's entities. Pipe colours are not measurements: they show the state the
  refrigerant should have in that part of the circuit.
- On non-NASA units *Defrosting* is concluded, not reported: the compressor runs with the four-way valve off while a
  room is set to heat.
- NASA units have no `Four-way valve` entity: the mode of the rooms then decides the direction.
- Without `Compressor frequency` the card takes the compressor as running above 60 W. That power is
  a one-minute average, so the drawing then lags by up to a minute.
- *DC voltage* is that of the inverter (about 310 V), not of the mains.
- Which pipe temperature belongs to gas and which to liquid is inferred, see
  [the protocol notes](../docs/non-nasa-protocol.md).
