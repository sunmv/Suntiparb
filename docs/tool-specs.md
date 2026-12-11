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
| HSFT-II-E | HSFT | Hostile Formation Tester - II Electronics | HETS | 4.12 | 248.50 | 0.000 | 3.125 (0.00) | – | 4.000 | 7.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HSFT-II | HSFT | Hostile Formation Tester - II Hydraulics and Mandrel | HETS | 7.06 | 472.00 | 0.000 | 3.125 (0.00) | – | 4.000 | 7.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HSFT UPR CHMBR-HUSC | HUSC | Upper Sample Chamber 0.9 gallon | HETS | 2.16 | 85.00 | 0.000 | 3.125 (0.00) | – | 3.125 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HSFT LWR CHMBR-HLSC | HLSC | Lower Sample Chamber 1.0 gallon | HETS | 2.14 | 85.00 | 0.000 | 3.125 (0.00) | – | 3.125 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HSFT J-Latch | HFTP | Hostile Formation Tester - J-Latch | HETS | 0.08 | 5.60 | 0.000 | 3.125 (0.00) | – | 3.125 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HSMHF | HSMHF | Hostile Serpentine Metal Hole Finder | General (Service Type: All) | 0.67 | 22.00 | 0.000 | 2.750 (0.00) | – | 3.000 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HSFT Electronics-HFTE | HFTE | Hostile Formation Tester Electronics (HSFT-I) | HETS | 3.50 | 152.00 | 0.000 | 2.750 (0.00) | – | 4.000 | 7.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HSFT Hydraulics Sub-HFTH | HFTH | Hostile Formation Tester Hydraulics (HSFT-I) | HETS | 3.08 | 200.00 | 0.000 | 3.125 (0.00) | – | 4.000 | 7.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HSFT Pad Std-HFTP | HFTP | Hostile Formation Tester Pad - Standard (HSFT-I) | HETS | 1.96 | 100.00 | 0.000 | 3.125 (0.00) | – | 4.000 | 7.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HGNI | HGNI_A | Hostile Gamma Neutron Instrument | HETS | 2.34 | 95.00 | 0.000 | 2.750 (0.00) | – | 2.750 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HDSN | HDSN-A | Hostile Dual Spaced Neutron | HETS | 1.91 | 86.00 | 0.000 | 2.750 (0.00) | – | 2.750 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HSDL | HSDL_A | Hostile Spectral Density Instrument | HETS | 2.82 | 120.00 | 0.000 | 2.750 (0.00) | – | 2.750 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HSDL_M | HSDL_M | Hostile Spectral Density Mandrel | HETS | 4.08 | 310.00 | 0.000 | 3.500 (0.00) | – | 3.500 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HWST | HWST | Hostile Wave Sonic Dipole Tool - 25K PSI | HETS | 12.53 | 595.00 | 0.000 | 2.750 (12.19) | 3.120 (8.23) | 4.750 | 12.250 | 0 / 0 | 0 | 0 | 100 / 100 | none (Is Rigid **not** ticked) |
| HACRT Instrument | HACRT | Array Compensated True Resistivity Instrument Section 20K | HETS | 3.31 | 50.00 | 0.000 | 2.790 (0.00) | 3.125 (0.03) | 4.250 | 12.250 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HACRT Sonde | HACRT_S | Array Compensated True Resistivity Sonde Section | HETS | 5.70 | 370.00 | 0.000 | 3.125 (0.00) | – | 4.250 | 12.250 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HDSN Bowspring Decentraliser | HEDS-O | Hostile Decentralizer Sub - Overbody (Part No 100011363, TOT LLS2LD0001) | **Overbody** (Service Type: All) | 1.49 | 6.60 | 0.000 | 3.750 (0.00) | – | 3.750 | 14.000 | 0 / 0 | 0 | 0 | 100 / 100 | **Is Decentralizer ✔**, Arm Width 1.50 in, Arm Count 1 |
| HSDL_M Pad | SDLP | Hostile Density Extendable Pad | **Overbody** (Service Type: All) | 0.78 | 65.00 | 0.000 | 4.750 (0.00) | – | 4.750 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HSDL Rollover Sleeve | HROS | HSDL Rollover Sleeve | **Overbody** | 0.47 | 21.40 | 0.000 | 3.750 (0.00) | – | 3.750 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| HSDL Transition Sleeve | HDTS | HSDL Transition Sleeve | **Overbody** | 0.23 | 7.39 | 0.000 | 3.750 (0.00) | – | 3.750 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | none |
| Hostile Metal Standoff | HMSO | Hostile Tool Metal Standoff | **Overbody** | 0.30 | 8.80 | 0.000 | 3.750 (0.00) | – | 3.750 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | **Is Standoff ✔, Is Rigid ✔** |
| HFWS Caged Standoff | HFCS | Hostile Full Wave Sonic Caged Metal and Rubber Standoff | **Overbody** | 0.41 | 7.94 | 0.000 | 5.000 (0.00) | 3.500 (0.23) | 5.000 | 20.000 | 0 / 0 | 0 | 0 | 100 / 100 | **Is Standoff ✔, Is Rigid ✔** |

Batch 1 (HRCH, HMCS, HPSU-II, H4TG-B, FJHA): all values match `docs/tool-library.md` (length, weight, OD).

Batch 2 (HSFT tools): length, weight, OD all match `docs/tool-library.md` ✔. HSFT-II-E and HSFT-II have **max hole size 7.000 in** (min 4.000 in) – the only tools so far
with a real hole-size limit (probe/packer reach). 8.5" open hole > 7.0" → the old app may warn/limit this;
6-1/8" hole fits. HSFT-I tools (HFTE, HFTH, HFTP pad) have the same 4.000–7.000 in range.
Batch 3: HSMHF, HFTE, HFTH, HFTP match the tool library ✔. H4TG-B was sent again – identical to batch 1 ✔.
Batch 4: HGNI, HDSN, HSDL, HSDL_M, HWST match the tool library ✔.
HWST is the longest tool (12.53 m) and has two ODs (2.750 in at 12.19 m, 3.120 in at 8.23 m from bottom),
min hole 4.750 / max 12.250 in. It is **not** flagged Is Rigid, yet the old app gave a bending error with HWST
("BHA starts bending at 2020 m … max length 14.55 m") → the bending check probably treats the whole BHA as rigid
(total length vs. hole/dogleg), not per-tool flags.
Batch 5: HACRT Instrument matches the tool library (50.00 lbs, 3.31 m, OD 2.790 in) ✔. OD2 3.125 in sits at
0.03 m from bottom (connection collar). Library lists max OD 2.790 – the app should use the larger of OD1/OD2
(3.125 in) for tool-fit checks.
Batch 6: HACRT_S, HEDS-O, SDLP, HROS, HDTS match the tool library ✔.

**Important finding – jewelry / overbody tools:**
- Jewelry tools have **Class = Overbody** (grey, fixed). This is how INSITE knows "add weight, not length".
- The bowspring decentraliser (HEDS-O) is the first tool with a flag: **Is Decentralizer ✔**, Arm Width 1.50 in,
  Arm Count 1. But its **Axial Friction is still 100 %** and SO force / normal force are **0**.
- So the friction reduction is **not** stored as a lower Axial Friction % (at least not for decentraliser, pad,
  sleeves). Possible explanations: (a) wheels/standoffs (Is Roller / Is Standoff) do have a lower %,
  (b) INSITE only uses OD (standoff from wall) and flags, (c) the overbody tools have no effect on friction at all.
  → Need a wheel tool and a metal standoff (HMSO-H / HSFO) screen to settle this; may also test in INSITE:
  same string with and without a wheel, compare tension.

Batch 7: HMSO and HFCS match the tool library ✔.

**Standoffs:** both have **Is Standoff ✔ and Is Rigid ✔**, Axial Friction still **100 %**.
→ Conclusion so far: INSITE does **not** lower Axial Friction % for jewelry. The effect of standoffs most likely
comes from the **flags + larger OD**: the standoff OD keeps the tool body off the wall (contact at the standoff,
not along the tool), and **Is Rigid** makes the standoffed section stiff → used in the BHA bending / rigid-length
check (explains the HWST string with 3 × HFCS caged standoffs giving "BHA starts bending … max length 14.55 m").
Friction coefficient itself stays the section friction (0.30 / 0.25 etc.).
- New app (proposal): keep the flags (Standoff, Rigid, Decentralizer, Roller, Knuckle, Jar, Centralizer);
  Axial Friction % field kept (default 100) for future use, e.g. a roller/wheel with a lower value if the user wants.
- Still open: a wheel tool (Is Roller?) – check if INSITE has one with a lower friction %.

HSFT-II shows extra tabs (Parameters, Output Records, Customer Variables) – not needed for tension.

### Observations / open questions
- **Axial Friction %** per tool: all main tools so far = 100 %. Jewelry (wheels, standoffs) probably has a lower
  value → this is how INSITE "calculates friction automatically". Need to see a wheel / standoff tool.
- **FJHA knuckle joint does not have "Is Knuckle" ticked** – may affect the rigid tool / bending check.
- Min hole size could be used for a tool-fit warning (hole ID < min hole size).
- Ratings tab not shown yet (pressure, temperature, tension ratings?).
