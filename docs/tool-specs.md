# Tool Specs (from INSITE "Edit Tool Properties")

Detailed properties of each tool, as shown in the old app. Complements `docs/tool-library.md`.
Serial / part numbers not stored.

## Edit Tool Properties – fields in the old app
Warning banner: "Tool properties changes affect all the services that contain the same tool type!"

**Tool Name and Description:** Name, Description, Picture, Class (e.g. Cable Head, HETS, General),
Service Type (Open Hole), Mnemonic, Supplier (Halliburton), Part No, TOT, Default Application, Export To ParaOffice.

**Tabs:** Dimensions, Sensors, Ratings, (Parameters, Output Records, Customer Variables on some tools).

**Dimensions tab:**
| Field | Unit | Notes |
|---|---|---|
| Length | m | |
| Weight | lbs | |
| I.D. | in | |
| O.D. 1 + offset | in, m from bottom of tool | offset 0 = OD1 at middle of tool |
| O.D. 2 + offset | in, m from bottom of tool | second OD (e.g. fishing neck) |
| Min Hole Size / Max Hole Size | in | hole size range the tool can run in |
| Min SO Force / Max SO Force | lbf | standoff / decentraliser spring force |
| Normal Force | lbf | |
| Max Deflection | deg | |
| Arm Width / Arm Count | in / – | for arm / caliper tools |
| **Axial Friction** | % | **friction multiplier for this tool (100 % = normal)** – likely how wheels/rollers reduce friction |
| **Rotary Friction** | % | |
| Flags | ☐ | Is Centralizer, Is Decentralizer, Is Roller, Is Knuckle, Is Jar, Is Standoff, Is Rigid, Is Multi Instance |

## Tools received so far

| Name | Mnemonic | Description | Class | Length m | Weight lbs | ID in | OD1 in (offset m) | OD2 in (offset m) | Min hole in | Max hole in | SO force min/max lbf | Normal force lbf | Max defl. deg | Axial / Rotary friction % | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| HRCH | HRCH | Hostile Releasable Cable Head | Cable Head | 2.23 | 101.40 | 0.000 | 2.750 (0.00) | 2.310 (1.97) | 3.750 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HMCS | HMCS | Hostile Multi Conductor Swivel | HETS | 1.19 | 66.14 | 0.000 | 2.750 (0.00) | – | 3.750 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HPSU-II | HPSU | HSFT-II - Hostile Power Supply Unit - 30K | HETS | 2.31 | 120.00 | 0.000 | 3.125 (0.00) | – | 3.125 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| H4TG-B | H4TG | Hostile Quad Telemetry Gamma Sub | HETS | 4.20 | 221.00 | 0.000 | 3.125 (0.00) | – | 3.500 | 12.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| FJHA | FJHA | Hostile Single Knuckle Joint | General | 0.88 | 48.50 | 0.000 | 2.750 (0.00) | – | 2.750 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none (Is Knuckle **not** ticked) |

All values match `docs/tool-library.md` (length, weight, OD).

### Observations / open questions
- **Axial Friction %** per tool: all main tools so far = 100 %. Jewelry (wheels, standoffs) probably has a lower
  value → this is how INSITE "calculates friction automatically". Need to see a wheel / standoff tool.
- **FJHA knuckle joint does not have "Is Knuckle" ticked** – may affect the rigid tool / bending check.
- Min hole size could be used for a tool-fit warning (hole ID < min hole size).
- Ratings tab not shown yet (pressure, temperature, tension ratings?).
