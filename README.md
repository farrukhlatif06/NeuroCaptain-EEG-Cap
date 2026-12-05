# Ultracortex Mark III — 3D-Printed EEG Headset (Basic Data Pack)

Open-source, 3D-printable headset for recording EEG, EMG and ECG, designed to work with the OpenBCI Cyton (8-channel) and CytonDaisy (16-channel) boards.

This repository collects the **basic build data** for the Ultracortex Mark III: the 3D-printed parts (STLs), the non-printed hardware list, suggested print settings and assembly tools.

**Source:** OpenBCI Documentation — Ultracortex Mark III (Deprecated)
https://docs.openbci.com/Deprecated/MarkIII/
Original design files: https://github.com/OpenBCI/Ultracortex
Designers: Aaron Trocola (Threeform), Conor Russomanno, Joel Murphy.
All design files belong to OpenBCI / the Ultracortex project and are open source — credit them when you reuse the files.

> Note: Part quantities below assume electrode holders for all **21 nodes** of the Mark III frame. With an 8-channel Cyton you only need 8 electrode units, with a 16-channel CytonDaisy you need 16 — plus spares.

---

## 1. 3D-Printed Parts (STLs included in this repo)

### FRAME — head circumference: small = 50–55 cm, medium = 55–60 cm, large = 60–65 cm
| Part | Qty | File |
|---|---|---|
| FRAME_FRONT | x1 | `STLs/FRAME/small/`, `STLs/FRAME/medium/`, `STLs/FRAME/large/` |
| FRAME_BACK | x1 | `STLs/FRAME/medium/`, `STLs/FRAME/large/` |

### MECH_PARTS (per electrode node)
| Part | Qty | File | Notes |
|---|---|---|---|
| OCTANUT | x21 | `STLs/MECH_PARTS/OCTANUT-TIGHT.stl` / `OCTANUT-NORMAL.stl` / `OCTANUT-LOOSE.stl` | Choose NORMAL first; if the OCTABOLT fit is too tight use LOOSE, if too loose use TIGHT |
| OCTABOLT | x21 | `STLs/MECH_PARTS/OCTABOLT_20.stl` | |
| OCTARING | x21 | `STLs/MECH_PARTS/OCTARING.stl` | |
| ELECTRODE_HOLDER | x21 | `STLs/MECH_PARTS/E_HOLDER.stl` | |
| QUADSTAR | x21 | `STLs/MECH_PARTS/QUADSTAR.stl` | Print in flexible filament (see settings) |
| Comfy Insert | x21 | `STLs/MECH_PARTS/Comfy_Insert.stl` | |

### BOARD MOUNT
| Part | Qty | File |
|---|---|---|
| BOARD_HOLDER | x1 | `STLs/HOLDER_AND_COVER/BOARD_HOLDER.stl` |
| BOARD_COVER — STANDARD | x1 | `STLs/HOLDER_AND_COVER/BOARD_COVER_STANDARD.stl` |
| BOARD_COVER — ADVANCED | x1 | `STLs/HOLDER_AND_COVER/BOARD_COVER_ADVANCED.stl` (extra hardware accessibility / if header rows are soldered on) |
| OCTATOOL | x1 | Download from the OpenBCI Ultracortex repo (MECH_PARTS) |

---

## 2. Non-Printed Parts

| Item | Qty | Specification |
|---|---|---|
| Weak spring (electrode mount) | x21 | Century Spring Corp. Stock # U-4 — rate 1.3 lbs/in |
| Strong spring (standoff) | x5 | Century Spring Corp. Stock # S-845 — rate 14 lb/in |
| Machine screw | x21 | Stainless steel pan head Phillips, 2-56 thread, 3/4" length (McMaster) |
| Hex nut | x42 | Stainless steel, 2-56 thread, 3/16" wide, 1/16" high (McMaster) |
| Drive screw (board mount) | x8 | 1/4" #4 drive screw (McMaster) |
| Wiring | x21 | Stripped from Gold Cup Electrodes or Touch-Proof Adapter Cables (OpenBCI) |
| Dry comb electrodes (hair sites) | x18 | 5 mm Ag/AgCl comb electrodes (FRI) |
| Dry flat electrodes (forehead etc.) | x3 | Disposable / reusable cup wet/dry EEG electrode (FRI) |
| Ear clip electrode (reference) | x2 | TDI-430 Ag/AgCl ear clip (FRI) |
| Brain-computer interface board | x1 | OpenBCI Cyton (8-ch) or CytonDaisy (16-ch) |
| Battery pack | x1 | Li-ion rechargeable, ~500 mAh (SparkFun / Adafruit) + charger |
| Zip ties | ~x10 | Standard |

---

## 3. Suggested Print Settings

| Part group | Material | Supports | Raft | Infill | Layer height | Shells | Speed |
|---|---|---|---|---|---|---|---|
| FRAME_FRONT / FRAME_BACK | PLA | YES | If supports don't stick | 20% | 0.2 mm | 3 | 50–70% |
| MECH_PARTS (OCTANUT / OCTABOLT / ELECTRODE_HOLDER) | PLA | NO | NO | 20% | 0.2 mm | 3 | 50–70% |
| BOARD_HOLDER / BOARD_COVER | PLA | NO | NO | 20% | 0.2 mm | 3 | 50–70% |
| QUADSTAR | NinjaFlex / SemiFlex | NO | NO | 10% | 0.27–0.3 mm | 2 | 30–50%, 230–250 °C |

---

## 4. Recommended Assembly Tools

1. Loctite super glue (cyanoacrylate)
2. Coarse flat & circular files
3. Medium sandpaper
4. Exacto blade
5. Phillips head screwdriver
6. Wire cutters
7. Needle-nose pliers
8. Snippers

---

## 5. Assembly Outline

1. Clean the FRAME and parts (sandpaper, file, snippers) — especially the frame nodes where the OCTANUTs sit.
2. Glue FRAME_FRONT and FRAME_BACK together with cyanoacrylate on a level surface.
3. Mount the BOARD_HOLDER with four #4 drive screws (expand frame holes with a 1/16" drill bit first).
4. Build the comfort nodes: Comfy Insert into the front of the ELECTRODE_HOLDER → spring into the back → slide the OCTABOLT over the top.
5. Glue the OCTANUTs (x21) flush into the frame nodes.
6. Embed the OpenBCI board + battery into the BOARD_HOLDER and secure with the BOARD_COVER.
7. Electrode positions follow the international **10–20 system**.

Full illustrated instructions: https://docs.openbci.com/Deprecated/MarkIII/

---

*Collected for the NeuroCaptain EEG cap project (Brainicas, Air University). Reference design only — NeuroCaptain uses its own redesigned spring-loaded electrode unit.*
