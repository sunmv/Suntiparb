# Tool Library

Source: Halliburton tool string diagrams (PDF) for the 5 standard WP53 strings, sent by the user.
Serial numbers are not stored (not needed for tension). Weights in **lbs** as on the diagrams (kg shown for reference).

**Rules from the diagrams:**
- *Jewelry* (overbody: standoffs, decentralisers, sleeves, pads) is a separate row attached to the tool above it.
  Its **weight is added to the total**, but its **length is NOT added** to total / accumulated length (it sits on the host tool).
- Max OD of jewelry is the contact OD (marked * on the diagrams).
- Max log speed (fpm) per tool; the string's max speed = slowest tool (tools without a logging sensor, e.g. MFT Jar, have no limit).

## 1. Tools

| Key | Mnemonic | Tool name | Type | Weight lbs | Weight kg | Length m | Max OD in | Max OD mm | Max log speed fpm | Note |
|---|---|---|---|---|---|---|---|---|---|---|
| HRCH | HRCH | Hostile Releasable Cable Head | main | 101.40 | 45.99 | 2.23 | 2.750 | 69.8 | 300 | fishing neck Ø2.310 in; load cell, temperature |
| HMSO | HMSO | Hostile Tool Metal Standoff | jewelry: standoff | 8.80 | 3.99 | 0.30 | 3.750 | 95.2 | 300 | overbody on HRCH / H4TG / HFTE |
| HMCS | HMCS | Hostile Multi Conductor Swivel | main | 66.14 | 30.00 | 1.19 | 2.750 | 69.8 | 300 |  |
| MFTJ | MFTJ | Impact Selector MFT Jar | main | 210.00 | 95.25 | 2.95 | 3.375 | 85.7 | – | no logging sensor → no speed limit (9 fpm in INSITE was a manual entry error) |
| H4TG-B | H4TG | Hostile Quad Telemetry Gamma Sub (H4TG-B) | main | 221.00 | 100.24 | 4.20 | 3.125 | 79.4 | 60 | gamma ray |
| H4TG-A | H4TG | Hostile Quad Telemetry Gamma Sub (H4TG-A) | main | 221.00 | 100.24 | 4.20 | 2.750 | 69.8 | 60 | gamma ray |
| FJHA | FJHA | Hostile Single Knuckle Joint | main (knuckle) | 48.50 | 22.00 | 0.88 | 2.750 | 69.8 | 300 | flexible joint |
| HGNI_A | HGNI_A | Hostile Gamma Neutron Instrument | main | 95.00 | 43.09 | 2.34 | 2.750 | 69.8 | 300 |  |
| HEDS-O | HEDS-O | Hostile Decentralizer Sub - Overbody (HDSN Bowspring Decentraliser) | jewelry: decentraliser | 6.60 | 2.99 | 1.49 | 3.750 | 95.2 | 300 | overbody on HGNI |
| HDSN-A | HDSN-A | Hostile Dual Spaced Neutron | main | 86.00 | 39.01 | 1.91 | 2.750 | 69.8 | 45 |  |
| HSDL_A | HSDL_A | Hostile Spectral Density Instrument | main | 120.00 | 54.43 | 2.82 | 2.750 | 69.8 | 300 |  |
| HROS | HROS | HSDL Rollover Sleeve | jewelry: sleeve | 21.40 | 9.71 | 0.47 | 3.750 | 95.2 | 300 | overbody on HSDL_A |
| HSDL_M | HSDL_M | Hostile Spectral Density Mandrel | main | 310.00 | 140.61 | 4.08 | 3.500 | 88.9 | 45 |  |
| HDTS | HDTS | HSDL Transition Sleeve | jewelry: sleeve | 7.39 | 3.35 | 0.23 | 3.750 | 95.2 | 300 | overbody on HSDL_M (x2) |
| SDLP | SDLP | Hostile Density Extendable Pad (HSDL_M Pad) | jewelry: pad | 65.00 | 29.48 | 0.78 | 4.750 | 120.6 | 60 | overbody on HSDL_M |
| HWST | HWST | Hostile Wave Sonic Dipole Tool - 25K PSI | main | 595.00 | 269.89 | 12.53 | 3.120 | 79.2 | 30 |  |
| HFCS | HFCS | Hostile Full Wave Sonic Caged Metal and Rubber Standoff (HFWS Caged Standoff) | jewelry: standoff | 7.94 | 3.60 | 0.41 | 5.000 | 127.0 | 300 | overbody on HWST (x3) |
| HACRT | HACRT | Array Compensated True Resistivity Instrument Section 20K | main | 50.00 | 22.68 | 3.31 | 2.790 | 70.9 | 120 |  |
| HACRT_S | HACRT_S | Array Compensated True Resistivity Sonde Section | main | 370.00 | 167.83 | 5.70 | 3.125 | 79.4 | 120 |  |
| HMSO-H | HMSO | Hacrt Hostile Tool Metal Standoff | jewelry: standoff | 11.00 | 4.99 | 0.30 | 4.250 | 107.9 | 300 | overbody on HACRT_S (x2) |
| TMSB | TMSB | Thermometer Sub | main | 12.00 | 5.44 | 0.21 | 2.750 | 69.8 | 300 |  |
| HSMHF | HSMHF | Hostile Serpentine Metal Hole Finder | main | 22.00 | 9.98 | 0.67 | 2.750 | 69.8 | 300 | bottom nose |
| HPSU-II | HPSU | HSFT-II - Hostile Power Supply Unit - 30K | main | 120.00 | 54.43 | 2.31 | 3.125 | 79.4 | 300 |  |
| HPSU | HPSU | Hostile Power Supply Unit (HSFT-I) | main | 120.00 | 54.43 | 2.17 | 2.750 | 69.8 | 300 |  |
| HSFT-II-E | HSFT | Hostile Sequential Formation Tester - II Electronics | main | 248.50 | 112.72 | 4.12 | 3.125 | 79.4 | 300 |  |
| HSFT-II-H | HSFT | Hostile Sequential Formation Tester - II Hydraulics and Mandrel | main | 472.00 | 214.10 | 7.06 | 3.125 | 79.4 | 300 |  |
| HSFO | HSFO | HSFT-II Standoff / Spin Collar | jewelry: standoff | 10.00 | 4.54 | 0.12 | 4.250 | 107.9 | 300 | overbody (x3) |
| HUSC | HUSC | Hostile Upper Sample Chamber 0.9 gallon | main | 85.00 | 38.56 | 2.16 | 3.125 | 79.4 | 300 |  |
| HLSC | HLSC | Hostile Lower Sample Chamber 1.0 gallon | main | 85.00 | 38.56 | 2.14 | 3.125 | 79.4 | 300 |  |
| HFTP-JL | HFTP | Hostile Formation Tester - J-Latch | main | 5.60 | 2.54 | 0.08 | 3.125 | 79.4 | 300 |  |
| CBHD55 | CBHD55 | Hostile Steel Cabbage Head 5 in O.D. | main | 35.00 | 15.88 | 0.28 | 5.000 | 127.0 | 300 | body Ø2.750 in, head Ø5.000 in (counted in length) |
| HFTE | HFTE | Hostile Formation Tester Electronics (HSFT-I) | main | 152.00 | 68.95 | 3.50 | 2.750 | 69.8 | 300 |  |
| HFTH | HFTH | Hostile Formation Tester Hydraulics (HSFT-I) | main | 200.00 | 90.72 | 3.08 | 3.125 | 79.4 | 300 |  |
| HSFS | HSFS | HSFT Standoff / Spin Collar (HSFT-I) | jewelry: standoff | 10.00 | 4.54 | 0.12 | 4.250 | 107.9 | 300 | overbody (x2) |
| HFTP | HFTP | Hostile Formation Tester Pad - Standard (HSFT-I) | main | 100.00 | 45.36 | 1.96 | 3.125 | 79.4 | 300 |  |
| STRN | STRN | Strain Gauge for HFTP | jewelry: other | 0.00 | 0.00 | 0.00 | 3.375 | 85.7 | 300 | overbody, 0 weight |
| HTJLATCH | HTJLATCH | Hostile Terminator J-latch | main | 2.00 | 0.91 | 0.09 | 2.750 | 69.8 | 200 |  |

## 2. Standard tool strings (top = cable head → bottom)

`↳` = jewelry on the tool above (weight counted, length not counted).

### T15-HQC-HWST-JAR-SERPENTINE
Diagram file: WP53-HQC-HWST-MFTJ-HSMHF.pdf — Total **2526.74 lbs (1146.11 kg)**, length **45.90 m**, max OD 5.000 in (127.0 mm), slowest tool 30 fpm. Diagram totals: 2526.74 lbs / 45.9 m ✔

| # | Tool | Weight lbs | Length m | OD in |
|---|---|---|---|---|
| 1 | HRCH – Hostile Releasable Cable Head | 101.40 | 2.23 | 2.750 |
|  | ↳ Hostile Tool Metal Standoff (standoff) | 8.80 | (0.30) | 3.750 |
| 2 | HMCS – Hostile Multi Conductor Swivel | 66.14 | 1.19 | 2.750 |
| 3 | MFTJ – Impact Selector MFT Jar | 210.00 | 2.95 | 3.375 |
| 4 | H4TG – Hostile Quad Telemetry Gamma Sub (H4TG-B) | 221.00 | 4.20 | 3.125 |
|  | ↳ Hostile Tool Metal Standoff (standoff) | 8.80 | (0.30) | 3.750 |
| 5 | FJHA – Hostile Single Knuckle Joint | 48.50 | 0.88 | 2.750 |
| 6 | HGNI_A – Hostile Gamma Neutron Instrument | 95.00 | 2.34 | 2.750 |
|  | ↳ Hostile Decentralizer Sub - Overbody (HDSN Bowspring Decentraliser) (decentraliser) | 6.60 | (1.49) | 3.750 |
| 7 | HDSN-A – Hostile Dual Spaced Neutron | 86.00 | 1.91 | 2.750 |
| 8 | HSDL_A – Hostile Spectral Density Instrument | 120.00 | 2.82 | 2.750 |
|  | ↳ HSDL Rollover Sleeve (sleeve) | 21.40 | (0.47) | 3.750 |
| 9 | HSDL_M – Hostile Spectral Density Mandrel | 310.00 | 4.08 | 3.500 |
|  | ↳ HSDL Transition Sleeve (sleeve) | 7.39 | (0.23) | 3.750 |
|  | ↳ Hostile Density Extendable Pad (HSDL_M Pad) (pad) | 65.00 | (0.78) | 4.750 |
|  | ↳ HSDL Transition Sleeve (sleeve) | 7.39 | (0.23) | 3.750 |
| 10 | FJHA – Hostile Single Knuckle Joint | 48.50 | 0.88 | 2.750 |
| 11 | HWST – Hostile Wave Sonic Dipole Tool - 25K PSI | 595.00 | 12.53 | 3.120 |
|  | ↳ Hostile Full Wave Sonic Caged Metal and Rubber Standoff (HFWS Caged Standoff) (standoff) | 7.94 | (0.41) | 5.000 |
|  | ↳ Hostile Full Wave Sonic Caged Metal and Rubber Standoff (HFWS Caged Standoff) (standoff) | 7.94 | (0.41) | 5.000 |
|  | ↳ Hostile Full Wave Sonic Caged Metal and Rubber Standoff (HFWS Caged Standoff) (standoff) | 7.94 | (0.41) | 5.000 |
| 12 | HACRT – Array Compensated True Resistivity Instrument Section 20K | 50.00 | 3.31 | 2.790 |
| 13 | HACRT_S – Array Compensated True Resistivity Sonde Section | 370.00 | 5.70 | 3.125 |
|  | ↳ Hacrt Hostile Tool Metal Standoff (standoff) | 11.00 | (0.30) | 4.250 |
|  | ↳ Hacrt Hostile Tool Metal Standoff (standoff) | 11.00 | (0.30) | 4.250 |
| 14 | TMSB – Thermometer Sub | 12.00 | 0.21 | 2.750 |
| 15 | HSMHF – Hostile Serpentine Metal Hole Finder | 22.00 | 0.67 | 2.750 |

### T-15-HSFT-II-JAR_Chamber
Diagram file: WP53-HSFT-II-MFTJ-CHAMBER-HSMHF.pdf — Total **1767.74 lbs (801.83 kg)**, length **30.27 m**, max OD 5.000 in (127.0 mm), slowest tool 60 fpm. Diagram totals: 1767.74 lbs / 30.27 m ✔

| # | Tool | Weight lbs | Length m | OD in |
|---|---|---|---|---|
| 1 | HRCH – Hostile Releasable Cable Head | 101.40 | 2.23 | 2.750 |
|  | ↳ Hostile Tool Metal Standoff (standoff) | 8.80 | (0.30) | 3.750 |
| 2 | HMCS – Hostile Multi Conductor Swivel | 66.14 | 1.19 | 2.750 |
| 3 | MFTJ – Impact Selector MFT Jar | 210.00 | 2.95 | 3.375 |
| 4 | HPSU – HSFT-II - Hostile Power Supply Unit - 30K | 120.00 | 2.31 | 3.125 |
| 5 | H4TG – Hostile Quad Telemetry Gamma Sub (H4TG-B) | 221.00 | 4.20 | 3.125 |
|  | ↳ Hostile Tool Metal Standoff (standoff) | 8.80 | (0.30) | 3.750 |
| 6 | FJHA – Hostile Single Knuckle Joint | 48.50 | 0.88 | 2.750 |
| 7 | HSFT – Hostile Sequential Formation Tester - II Electronics | 248.50 | 4.12 | 3.125 |
|  | ↳ HSFT-II Standoff / Spin Collar (standoff) | 10.00 | (0.12) | 4.250 |
| 8 | HSFT – Hostile Sequential Formation Tester - II Hydraulics and Mandrel | 472.00 | 7.06 | 3.125 |
|  | ↳ HSFT-II Standoff / Spin Collar (standoff) | 10.00 | (0.12) | 4.250 |
| 9 | HUSC – Hostile Upper Sample Chamber 0.9 gallon | 85.00 | 2.16 | 3.125 |
|  | ↳ HSFT-II Standoff / Spin Collar (standoff) | 10.00 | (0.12) | 4.250 |
| 10 | HLSC – Hostile Lower Sample Chamber 1.0 gallon | 85.00 | 2.14 | 3.125 |
| 11 | HFTP – Hostile Formation Tester - J-Latch | 5.60 | 0.08 | 3.125 |
| 12 | CBHD55 – Hostile Steel Cabbage Head 5 in O.D. | 35.00 | 0.28 | 5.000 |
| 13 | HSMHF – Hostile Serpentine Metal Hole Finder | 22.00 | 0.67 | 2.750 |

### T-15-HSFT-I JAR CHAMBERS-SERPENTINE
Diagram file: WP53-HSFT-I-MFTJ-CHAMBER-HSMHF.pdf — Total **1498.04 lbs (679.50 kg)**, length **27.49 m**, max OD 5.000 in (127.0 mm), slowest tool 60 fpm. Diagram totals: 1498.04 lbs / 27.49 m ✔

| # | Tool | Weight lbs | Length m | OD in |
|---|---|---|---|---|
| 1 | HRCH – Hostile Releasable Cable Head | 101.40 | 2.23 | 2.750 |
|  | ↳ Hostile Tool Metal Standoff (standoff) | 8.80 | (0.30) | 3.750 |
| 2 | HMCS – Hostile Multi Conductor Swivel | 66.14 | 1.19 | 2.750 |
| 3 | MFTJ – Impact Selector MFT Jar | 210.00 | 2.95 | 3.375 |
| 4 | HPSU – Hostile Power Supply Unit (HSFT-I) | 120.00 | 2.17 | 2.750 |
| 5 | H4TG – Hostile Quad Telemetry Gamma Sub (H4TG-B) | 221.00 | 4.20 | 3.125 |
|  | ↳ Hostile Tool Metal Standoff (standoff) | 8.80 | (0.30) | 3.750 |
| 6 | FJHA – Hostile Single Knuckle Joint | 48.50 | 0.88 | 2.750 |
| 7 | HFTE – Hostile Formation Tester Electronics (HSFT-I) | 152.00 | 3.50 | 2.750 |
|  | ↳ Hostile Tool Metal Standoff (standoff) | 8.80 | (0.30) | 3.750 |
| 8 | HFTH – Hostile Formation Tester Hydraulics (HSFT-I) | 200.00 | 3.08 | 3.125 |
|  | ↳ HSFT Standoff / Spin Collar (HSFT-I) (standoff) | 10.00 | (0.12) | 4.250 |
| 9 | HFTP – Hostile Formation Tester Pad - Standard (HSFT-I) | 100.00 | 1.96 | 3.125 |
|  | ↳ HSFT Standoff / Spin Collar (HSFT-I) (standoff) | 10.00 | (0.12) | 4.250 |
|  | ↳ Strain Gauge for HFTP (other) | 0.00 | (0.00) | 3.375 |
| 10 | HUSC – Hostile Upper Sample Chamber 0.9 gallon | 85.00 | 2.16 | 3.125 |
| 11 | HLSC – Hostile Lower Sample Chamber 1.0 gallon | 85.00 | 2.14 | 3.125 |
| 12 | HFTP – Hostile Formation Tester - J-Latch | 5.60 | 0.08 | 3.125 |
| 13 | CBHD55 – Hostile Steel Cabbage Head 5 in O.D. | 35.00 | 0.28 | 5.000 |
| 14 | HSMHF – Hostile Serpentine Metal Hole Finder | 22.00 | 0.67 | 2.750 |

### T-15-HTC-JAR-SERPENTINE
Diagram file: WP53-HTC-MFTJ-HSMHF.pdf — Total **1859.42 lbs (843.42 kg)**, length **32.49 m**, max OD 4.750 in (120.6 mm), slowest tool 45 fpm. Diagram totals: 1859.42 lbs / 32.49 m ✔

| # | Tool | Weight lbs | Length m | OD in |
|---|---|---|---|---|
| 1 | HRCH – Hostile Releasable Cable Head | 101.40 | 2.23 | 2.750 |
|  | ↳ Hostile Tool Metal Standoff (standoff) | 8.80 | (0.30) | 3.750 |
| 2 | HMCS – Hostile Multi Conductor Swivel | 66.14 | 1.19 | 2.750 |
| 3 | MFTJ – Impact Selector MFT Jar | 210.00 | 2.95 | 3.375 |
| 4 | H4TG – Hostile Quad Telemetry Gamma Sub (H4TG-A) | 221.00 | 4.20 | 2.750 |
|  | ↳ Hostile Tool Metal Standoff (standoff) | 8.80 | (0.30) | 3.750 |
| 5 | FJHA – Hostile Single Knuckle Joint | 48.50 | 0.88 | 2.750 |
| 6 | HGNI_A – Hostile Gamma Neutron Instrument | 95.00 | 2.34 | 2.750 |
|  | ↳ Hostile Decentralizer Sub - Overbody (HDSN Bowspring Decentraliser) (decentraliser) | 6.60 | (1.49) | 3.750 |
| 7 | HDSN-A – Hostile Dual Spaced Neutron | 86.00 | 1.91 | 2.750 |
| 8 | HSDL_A – Hostile Spectral Density Instrument | 120.00 | 2.82 | 2.750 |
|  | ↳ HSDL Rollover Sleeve (sleeve) | 21.40 | (0.47) | 3.750 |
| 9 | HSDL_M – Hostile Spectral Density Mandrel | 310.00 | 4.08 | 3.500 |
|  | ↳ HSDL Transition Sleeve (sleeve) | 7.39 | (0.23) | 3.750 |
|  | ↳ Hostile Density Extendable Pad (HSDL_M Pad) (pad) | 65.00 | (0.78) | 4.750 |
|  | ↳ HSDL Transition Sleeve (sleeve) | 7.39 | (0.23) | 3.750 |
| 10 | HACRT – Array Compensated True Resistivity Instrument Section 20K | 50.00 | 3.31 | 2.790 |
| 11 | HACRT_S – Array Compensated True Resistivity Sonde Section | 370.00 | 5.70 | 3.125 |
|  | ↳ Hacrt Hostile Tool Metal Standoff (standoff) | 11.00 | (0.30) | 4.250 |
|  | ↳ Hacrt Hostile Tool Metal Standoff (standoff) | 11.00 | (0.30) | 4.250 |
| 12 | TMSB – Thermometer Sub | 12.00 | 0.21 | 2.750 |
| 13 | HSMHF – Hostile Serpentine Metal Hole Finder | 22.00 | 0.67 | 2.750 |

### T-15-HWST- JAR-SERPENTINE
Diagram file: WP53-HWST-MFTJ-HSMHF.pdf — Total **1342.46 lbs (608.93 kg)**, length **25.02 m**, max OD 5.000 in (127.0 mm), slowest tool 30 fpm. Diagram totals: 1342.46 lbs / 25.02 m ✔

| # | Tool | Weight lbs | Length m | OD in |
|---|---|---|---|---|
| 1 | HRCH – Hostile Releasable Cable Head | 101.40 | 2.23 | 2.750 |
|  | ↳ Hostile Tool Metal Standoff (standoff) | 8.80 | (0.30) | 3.750 |
| 2 | HMCS – Hostile Multi Conductor Swivel | 66.14 | 1.19 | 2.750 |
| 3 | MFTJ – Impact Selector MFT Jar | 210.00 | 2.95 | 3.375 |
| 4 | H4TG – Hostile Quad Telemetry Gamma Sub (H4TG-B) | 221.00 | 4.20 | 3.125 |
|  | ↳ Hostile Tool Metal Standoff (standoff) | 8.80 | (0.30) | 3.750 |
| 5 | FJHA – Hostile Single Knuckle Joint | 48.50 | 0.88 | 2.750 |
| 6 | HWST – Hostile Wave Sonic Dipole Tool - 25K PSI | 595.00 | 12.53 | 3.120 |
|  | ↳ Hostile Full Wave Sonic Caged Metal and Rubber Standoff (HFWS Caged Standoff) (standoff) | 7.94 | (0.41) | 5.000 |
|  | ↳ Hostile Full Wave Sonic Caged Metal and Rubber Standoff (HFWS Caged Standoff) (standoff) | 7.94 | (0.41) | 5.000 |
|  | ↳ Hostile Full Wave Sonic Caged Metal and Rubber Standoff (HFWS Caged Standoff) (standoff) | 7.94 | (0.41) | 5.000 |
| 7 | HTJLATCH – Hostile Terminator J-latch | 2.00 | 0.09 | 2.750 |
| 8 | CBHD55 – Hostile Steel Cabbage Head 5 in O.D. | 35.00 | 0.28 | 5.000 |
| 9 | HSMHF – Hostile Serpentine Metal Hole Finder | 22.00 | 0.67 | 2.750 |

## 3. Comparison with old-app (IWI Design) tool strings
| Diagram string | Diagram total | Old-app string | Old-app total |
|---|---|---|---|
| T15-HQC-HWST-JAR-SERPENTINE | 2526.74 lbs = 1146.10 kg, 45.90 m | T15-HQC-HWST-JAR-SERPENTINE | 1146.11 kg, 45.90 m ✔ |
| T-15-HWST- JAR-SERPENTINE | 1342.46 lbs = 608.93 kg, 25.02 m | T-15-HWST- JAR-SERPENTINE | 608.93 kg, 25.02 m ✔ |
| T-15-HSFT-II-JAR_Chamber | 1767.74 lbs = 801.84 kg, 30.27 m | IWI-401-HSFT2 JAR CHAMBERS-SERP | 802.20 kg, 30.47 m (close, small differences) |
| T-15-HSFT-I JAR CHAMBERS-SERPENTINE | 1498.04 lbs = 679.50 kg, 27.49 m | IWI-301-HSFT JAR CHAMBERS-ATCHF | 659.09 kg, 26.76 m (different config) |
| T-15-HTC-JAR-SERPENTINE | 1859.42 lbs = 843.42 kg, 32.49 m | IWI-101-HTC SO / IW JAR-SERPENTINE | 872.84 / 910.65 kg (different config) |
