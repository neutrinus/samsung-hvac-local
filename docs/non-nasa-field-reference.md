# Non-NASA field reference

This page lists what the fields of the Non-NASA messages mean according to Samsung's own service
software, next to what has been seen on real systems. It complements
[the protocol notes](non-nasa-protocol.md), which are written from bus logs.

## Where this comes from

S-NET Pro 1.5.3 (2019), the service program for the older RS485 protocol, ships one rule file per
product family. Each file names the fields of every message bit by bit. The lists below restate
those definitions in the byte numbering of the protocol notes (byte 0 is the start byte `32`, the data
are bytes 4 to 11). Nothing here was copied from a running unit unless a line says so.

How sure each line is:

- **seen**: the field behaves as described in logs of an AJ080RCJ4EG multi split with four
  AR09RXWXCWKNEU or of an AR12RXWXCWKNEU single split (one night of each, about 1.2 million frames).
- **defined**: the rule files say so; not checked against a unit.
- **differs**: the rule files say so, the units above do something else.

The program does not detect a dialect. A technician picks the product family by hand, and the same
message number can hold different fields in different families. Families that matter for split and
multi split units on F1/F2: *RAC Inverter 485*, *Single Inverter*, *Single Inverter (2011)*,
*Single Non-Inverter*, *FJM*, *FJM+*, *FJM2*, *Super FJM*. The indoor unit messages are shared by
all of them. Units from 2019 mix these definitions (the single split above has the `f3` of *RAC
Inverter 485* and the `f4` of *Single Inverter (2011)*) and send messages that no rule file has
(`8d`, `a5`, `c5`). That is why this component decides per reading and not per family.

Temperatures written as "minus 55" are one byte holding the temperature in °C plus 55.

## Indoor unit

### `20` state

| Byte | Field | Status |
|---|---|---|
| 4 | bit `80`: the unit is set to Fahrenheit; low 7 bits: set temperature, minus 55 | seen (Celsius only) |
| 5 | room temperature, minus 55 | seen |
| 6 | indoor coil inlet, minus 55 | seen |
| 7 | upper 5 bits: swing, 26 vertical, 27 horizontal, 28 both, 31 stopped; low 3 bits: fan, 0 auto, 2 low, 4 middle, 5 high, 6 "fresh" (natural wind) | seen |
| 8 | mask: `80` on, `40` high load, `20` auto, `10` defrost, `08` fan, `04` dry, `02` cool, `01` heat | seen: `81` heat, `82` cool, `84` dry, `a2` auto while cooling; `10` and `40` not seen |
| 9 | load mask: `80` start delay released, `40` master, `20` shortened time, `10` filter, `08` and `04` compressor wanted, `02` four-way valve, `01` outdoor fan | seen: `0c` while the room calls for heat or cold; `10` on exactly the units that showed the filter sign |
| 10 | indoor error mask: `80` coil outlet sensor, `40` loading failure, `20` expansion valve stuck open, `10` float switch, `08` communication, `04` fan, `02` coil sensor, `01` room sensor | defined (always 0 in the logs) |
| 11 | indoor coil outlet, minus 55 | seen |

### `21` unit information

Byte 7, low 6 bits, is a sub-page; the unit cycles through them.

| Sub-page | Field | Status |
|---|---|---|
| any | byte 4: protection and setting flags, low 3 bits: control level (which controller has priority); byte 6: group address (two nibbles) | defined |
| 0 | software of the indoor unit: bytes 8-9 database code; byte 10 high nibble year, low nibble month; byte 11 upper 5 bits day, low 3 bits revision | seen as data: all five AR..RXWX units send `93 4a 82 08` (year 8, month 2, day 1) |
| 1, 2, 3 | product option code, two digits per byte with the low nibble first | seen, see Identification in the protocol notes |
| 3 | byte 10: kind of indoor unit: 10-19 wall mounted, 30-39 1-way, 40-49 2-way, 50 4-way, 60-69 duct, 70-79 ceiling, 80-89 console | defined |
| 4 | bytes 8-9: software options K1 to K12, one bit each | defined |
| 5 | bytes 8-9: error code of the indoor unit | defined (0 in the logs) |
| 9, 10, 11, 12 | serial number, four characters per sub-page | defined; the units above send sub-pages 0 to 8 only |

### `40` capacity

| Byte | Field | Status |
|---|---|---|
| 4-5 | low 13 bits: expansion valve of the indoor unit | defined (units without one send 0) |
| 9 | capacity code; the rule files give kW = code / 8.6 | seen: 27 (3.1 kW) on AR09, 30 (3.5 kW) on AR12, 61 (7.1 kW) on a unit rated 7.1 kW; the code falls in WindFree cooling |
| 10 | discharge air temperature of the indoor unit | defined |
| 11 | low nibble: heat demand of the room ("delta Q") | seen: 7 or 3 full demand, 5 and 4 reduced, 0 none |

### `28` installation option, `1c` history, `2f` temperatures

- `28`: byte 11 is the kind of option code (2 = installation option), byte 4 the page; pages 0 and 1
  hold the digits, two per byte with the low nibble first. *seen*
- `1c`: byte 4 is the page. Page 7: error history 1 to 3 in bytes 5-6, 7-8, 9-10. Page 8: error
  history 4 in bytes 5-6 and 5 in bytes 10-11. *seen* (the codes are decimal numbers in BCD, `05 54`
  is E554)
- `2f`: the rule files name only bytes 8-9, "coil middle", in 0.1 °C. *seen*: bytes 6-7 room,
  8-9 and 10-11 two coil temperatures in 0.1 °C.

## Outdoor unit

### `c0`, `c1`, `c3`

| Message | Byte | Field | Status |
|---|---|---|---|
| `c0` | 4 | low 2 bits: 0 stopped, 1 cooling, 2 heating | seen |
| `c0` | 5 | error mask: `01` outdoor sensor, `02` discharge sensor, `04` condenser sensor, more bits per family | defined |
| `c0` | 6 | loads: `80` four-way valve, `20` hot gas valve, `04` compressor | seen (`80`, `04`) |
| `c0` | 8 | outdoor temperature, minus 55 | seen |
| `c0` | 9 | condenser middle, minus 55 (*RAC Inverter 485*) | defined |
| `c0` | 10 | discharge temperature, minus 55 | seen |
| `c0` | 11 | condenser outlet, minus 55 | seen |
| `c1` | 4-5 | expansion valve | defined |
| `c1` | 8 | compressor sump or overload protector temperature, minus 55 | seen on the multi split; the single split sends `ff` |
| `c1` | 9 | suction temperature, minus 55 (*RAC Inverter 485*) | defined |
| `c1` | 10, 11 | low and high pressure in 0.1 kgf/cm², the high one plus 16 (*RAC Inverter 485*) | defined |
| `c3` | 7 | outdoor fan step | defined |
| `c3` | 8 | second outdoor fan in 10 rpm (*RAC Inverter 485*) | defined |

### `f0` inverter state

| Byte | Field | Status |
|---|---|---|
| 4 | protection control: `80` freeze, `40` overload (heating), `20` defrost, `10` discharge temperature, `08` total current | defined (no protection event in the logs) |
| 5, 6, 7 | ordered, target and current compressor frequency in Hz | seen |
| 8 | outdoor fan in 10 rpm | seen |
| 9 | `80` power factor correction on, `40` four-way valve; next 2 bits: outdoor fan off, low, high | seen: `40` in heating; `80` never set on either system |
| 10-11 | error code, 16 bit | seen (E554 as `02 2a`) |

### `f1`, `f2`, `f3`, `f4`

| Message | Byte | Field | Status |
|---|---|---|---|
| `f1` | 4-5, 6-7, 8-9, 10-11 | expansion valves 1 to 4 in steps | seen (multi split: ports A to D; single split: the first only) |
| `f2` | 4-5 | a fifth expansion valve (*FJM2*) | defined |
| `f2` | 5, 6, 7, 10 | condenser temperature, discharge temperature, current in 0.1 A, overload protector (*RAC Inverter 485*) | defined |
| `f3` | 4 | highest frequency allowed for the running combination | seen |
| `f3` | 5 | sum of the capacity the indoor units ask for | seen |
| `f3` | 6 | upper 3 bits: frequency `80` held, `40` being lowered, `20` slowed; low 5 bits: operating state (below) | seen on the multi split: 1 stopped, 2 at start, 4 running. The single split shows 2 while running: its family numbers the states differently |
| `f3` | 7 | target discharge temperature, minus 55 | defined (the values are plausible in the logs) |
| `f3` | 8 | current in 0.1 A | seen, checked against a meter |
| `f3` | 9 | DC link voltage in 2 V (*FJM2*, *Single Inverter*); not defined for *RAC Inverter 485* | seen on the multi split; 0 on single splits, and a 0/1 flag on an RC071DHXEA |
| `f3` | 10 | counter of the three minute restart delay | seen changing on the multi split, always 0 on the single split |
| `f3` | 11 | `01` cold draft prevention off, `02` speed fan wanted | defined |
| `f4` | 4 | heat sink temperature, minus 55 (*Single Inverter (2011)*) | defined (the values are plausible on the single split) |
| `f4` | 5 | DC link voltage of three-phase units, 2 V per count plus 510 | defined |
| `f4` | 6 | DC link voltage in 2 V | seen on two single splits |
| `f4` | 7 | current in 0.1 A | differs: whole amperes on the single split |
| `f4` | 8-9 | high pressure | defined |

Operating states in `f3` byte 6 (*FJM2*): 0 start prohibited, 1 off, 2 safety start, 3 stasis,
4 normal, 5 defrost, 6 non-stop defrost, 7 pump down, 8 compressor down, 9 EER test, 10 line jig,
11 test operation, 12 remote test, 13 rated operation, 14 PC test, 15 pipe check, 16 refrigerant
charging, 17 refrigerant recovery.

### `f8` software versions, `80`, `88`

- `f8`, byte 4 is the page. Page 1, main processor: bytes 5-6 upper 12 bits database code, next
  nibble a revision letter (0 = A); byte 7 year and month (one nibble each); byte 8 day (two
  digits); byte 10 capacity; byte 11 model group and refrigerant. Page 2, inverter processor: the
  same layout in bytes 5 to 8, and the date of the EEPROM data in bytes 10-11 (year, month, day).
  *seen as data*: the multi split sends `82 00 93 14` on page 1, read as code 2080 A of 2019-03-14;
  the single split `78 b0 7b 06`, code 1931 A of 2017-11-06. The inverter page did not read as a
  date on either unit.
- `80` (*Single Inverter (2011)*): byte 4 low 3 bits outdoor mode (0 stopped, 1 cooling, 2 heating),
  byte 5 operating state (0 off, 1 safety start, 2 normal, 3 oil balance, 4 oil recovery, 5 defrost,
  10 test operation, 11 refrigerant charging, 16 pump down stop, 21 non-stop defrost, 23 rated
  operation), byte 10 capacity. *defined*
- `88`: bytes 5-6 error code. *seen* on the single split while an error was active.

## Controller

The service program registers as controller `d0` and speaks to the outdoor unit `c8`:

| Frame (bytes 3 on) | Meaning |
|---|---|
| `d1 d2 00 ...` | register on the bus |
| `c6 00 d2 05 ...` | ask for control |
| `c6 00 00 ...` | answer to the outdoor unit's poll |
| `f3 01` to `f3 06` | ask for stored data (error history, report data); not used by this component |

Its command to an indoor unit is the `b0` this component sends:

| Byte | Field |
|---|---|
| 4 | `1f` |
| 5 | room temperature as the unit reports it in `20` byte 5 (an older code path sends `04`) |
| 6 | low 5 bits: set temperature; upper bits: fan, `00` auto, `40` low, `80` middle, `a0` high, `e0` natural wind |
| 7 | mode: 0 auto, 1 cool, 2 dry, 3 fan, 4 heat; 7, 15, 23, 31 and 79 are modes of ventilators |
| 8 | `f0` on, `c0` off, plus `04`, or `06` for an individual command |
| 9 | `21` |

The program has no command for Quiet, WindFree, the display or the filter reset. The filter reset
bit (`20` in byte 7) comes from the wired remote's protocol and was confirmed on hardware; see the
protocol notes.

The program can also write option codes into indoor units. Those messages are left out here on
purpose: a wrong option code misconfigures the unit.

## Where the files are

The rule files and readable tables made from them are kept outside this repository (Samsung's
files are not ours to publish). The tables name every field of every family; this page holds the
part that matters for split and multi split units.
