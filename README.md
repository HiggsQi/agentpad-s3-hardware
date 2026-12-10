# AgentPad S3 Hardware (`Rev 2.0` Production Release)

<p align="left">
  <img src="https://img.shields.io/badge/Hardware-Rev%202.0%20Final-2ea44f?style=for-the-badge" alt="Rev 2.0">
  <img src="https://img.shields.io/badge/KiCad-9.0%20ERC%200%2F0%20%7C%20DRC%200%2F0-314CB0?style=for-the-badge" alt="KiCad 9">
  <img src="https://img.shields.io/badge/EasyEDA%20Pro-Native%20.epro2%20DRC%200-1890FF?style=for-the-badge" alt="EasyEDA Pro">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License"></a>
</p>

**AgentPad S3 (`Rev 2.0`)** is an original, open-source **4-layer ESP32-S3 wireless/wired 13-key developer macropad PCB** engineered for AI-agent and coding workflows — featuring **USB-C + BLE 5.0**, **2100 mAh LiPo with AN1149 Load-Sharing**, **13× Kailh Choc V2 hot-swap keys (12× 1U + 1× 2U PCB-mount stabilizer primary key)**, **21× reverse-mount SK6812 MINI-E RGB LEDs**, an **Alps EC11E rotary encoder**, an **Alps RKJXV 2-axis planar analog joystick**, and a **4-segment PCB capacitive touch strip**, all packed inside JLCPCB's **`100.0 × 100.0 mm`** 4-layer board footprint.

---

## 3D & 2D PCB Preview (`Rev 2.0`)

| Isometric 3D View | Top View (`F.Cu` / Controls & Touch) | Bottom View (`B.Cu` / Single-Sided SMT) |
| :---: | :---: | :---: |
| ![3D Isometric](docs/renders/pcb_3d_iso.png) | ![3D Top](docs/renders/pcb_3d_top.png) | ![3D Bottom](docs/renders/pcb_3d_bottom.png) |

<details>
<summary><b>Click to view 4-Layer Routing & 5-Sheet Schematics</b></summary>

| All Layers 2D | Top Copper + Silk | Bottom Copper + Silk | `In1.Cu` (Solid GND) | `In2.Cu` (`+3V3` / `V_LED`) |
| :---: | :---: | :---: | :---: | :---: |
| ![2D All](docs/renders/pcb_2d_all.png) | ![2D Front](docs/renders/pcb_2d_front.png) | ![2D Back](docs/renders/pcb_2d_back.png) | ![In1 GND](docs/renders/pcb_2d_in1_gnd.png) | ![In2 PWR](docs/renders/pcb_2d_in2_pwr.png) |

| Root Architecture | Power & USB-C | ESP32-S3 MCU | Inputs (13-Key + EC11 + Joystick + Touch) | 21× SK6812 RGB Chain |
| :---: | :---: | :---: | :---: | :---: |
| ![Root](docs/schematic/00_root_architecture.png) | ![Power](docs/schematic/01_power_usb.png) | ![MCU](docs/schematic/02_mcu_esp32s3.png) | ![Inputs](docs/schematic/03_inputs.png) | ![RGB](docs/schematic/04_rgb_leds.png) |

</details>

---

## Hardware Specifications (`Rev 2.0`)

| Subsystem | Specification |
| :--- | :--- |
| **Board Outline & Stackup** | `100.0 × 100.0 mm` (`R6.0 mm` corners), 4-Layer `JLC04161H-7628` (1.6 mm FR-4, 1 oz outer / 0.5 oz inner), Green Solder Mask, ENIG, **Single-Sided Bottom SMT (`158` SMD parts, `0` Top SMD)** |
| **MCU & Wireless** | `ESP32-S3-WROOM-1-N16R8` (16 MB Flash, 8 MB Octal PSRAM, Native USB 2.0 FS + BLE 5.0) with full 4-layer 15 mm RF antenna keepout |
| **Power & Charging** | USB-C 16P (`TYPE-C-31-M-12`, dual `5.1kΩ` CC pull-downs, `USBLC6-2SC6` ESD) → `2.0A` PTC → `TP4056` (`800 mA` charge) + `AO3401A` / `SS34` AN1149 Load-Sharing → logic-switched soft-start `AO3401A` main power gate (`MSK12C02` side switch, `0 µA` off-state battery drain) → `TLV62569` 2A 3.3V Buck + `AO3401A`/`AO3400A` soft-start RGB power gate (`LED_PWR_EN`) |
| **Keys & Stabilizer** | `13×` Kailh Choc V2 hot-swap sockets (`CPG135001S30`, 12× 1U + 1× 2U `SW13`) with 1N4148W NKRO matrix; `SW13` uses low-profile **Choc V2 2U PCB-mount stabilizer** (`Choc_v2_PCBMountStab_2u`, Wire-South, zero plate dependency) |
| **Auxiliary Controls** | `Alps EC11E18244AU` push-button rotary encoder (`36/18 PPR`, RC hardware debounce, use `OD ≤ 16 mm` knob) + `Alps RKJXV122400R` 2-axis analog joystick with push switch + 4-segment PCB capacitive touch strip (`TP1`) |
| **RGB Lighting** | `21×` reverse-mount `SK6812 MINI-E` (13 per-key + 8 perimeter underglow/light-pipe) driven via `SN74LVC1T45` 3.3V→`V_LED` level shifter with `3× 22 µF` bulk storage |
| **Verification Status** | **10/10 independent specialist audit PASS (`0 P0 / 0 P1`)** · KiCad 9 **ERC `0/0`**, **DRC `0/0/0`** · EasyEDA Pro Native **SCH DRC `0` errors**, **PCB DRC `0` violations**, **`0` ratlines** |

---

## Repository Layout

```text
agentpad-s3-hardware/
├── README.md
├── LICENSE
├── docs/
│   ├── DESIGN_SPEC.md                         # Full Rev 2.0 architecture, pinout, coordinates & authoritative BOM changes
│   ├── REV2_FINAL_DELIVERY.md                 # Concise delivery summary & JLCPCB ordering checklist
│   ├── AUDIT_REPORT_10AGENT.md                # 10-specialist cross-audit report (all P0/P1 closed)
│   ├── cpl_rotation_notes.md                  # CPL rotation & pin-1 polarity audit notes
│   ├── schematic/                             # 5-sheet schematic PDF & high-res PNGs
│   └── renders/                               # 3D raytraced & 2D tight-cropped KiCad PCB renders
├── hardware/
│   ├── kicad/                                 # Complete KiCad 9 project (5-sheet .kicad_sch, 4-layer .kicad_pcb, custom symbols & footprints)
│   └── easyeda-pro/                           # Native EasyEDA Pro project (AgentPadS3_Rev2_Native.epro2) & KiCad archive
├── manufacturing/
│   ├── jlcpcb-kicad/                          # ⭐ Authoritative JLCPCB Gerbers ZIP, Bottom-only SMT BOM/CPL, THT/Mech BOM & layer PDF
│   └── easyeda-pro-native/                    # EasyEDA Pro native 4-layer ENIG Gerbers ZIP, PCB PDF, SMT BOM/CPL & THT/Mech BOM CSVs
└── verification/
    ├── kicad_erc_report.json                  # KiCad 9 ERC report (0 errors / 0 warnings)
    ├── kicad_drc_routed.json                  # KiCad 9 DRC report (0 errors / 0 unconnected)
    ├── lceda_sch_drc_report.json              # EasyEDA Pro Schematic DRC report (0 errors)
    └── lceda_pcb_drc_report.json              # EasyEDA Pro PCB DRC report (0 violations, 0 ratlines)
```

---

## Quick Ordering Guide (JLCPCB / 嘉立创)

### Option A — Upload Authoritative KiCad Manufacturing Pack (`manufacturing/jlcpcb-kicad/`)

1. **PCB Fabrication**: Upload [`manufacturing/jlcpcb-kicad/agentpad_s3_jlcpcb_gerbers.zip`](manufacturing/jlcpcb-kicad/agentpad_s3_jlcpcb_gerbers.zip)
   - Layers: **4 Layers** (`JLC04161H-7628`, `1.6 mm`) · Dimensions: `100.0 × 100.0 mm` · Surface Finish: **ENIG** (recommended for flat capacitive touch pads & reliable Choc V2 hot-swap pads) · Solder Mask: Green (or custom).
2. **PCBA (Single-Sided Bottom SMT)**:
   - Assembly Side: **Bottom side only** (`158` SMD placements, `0` Top SMD).
   - BOM: [`manufacturing/jlcpcb-kicad/agentpad_s3_jlcpcb_bom.csv`](manufacturing/jlcpcb-kicad/agentpad_s3_jlcpcb_bom.csv)
   - CPL: [`manufacturing/jlcpcb-kicad/agentpad_s3_jlcpcb_cpl.csv`](manufacturing/jlcpcb-kicad/agentpad_s3_jlcpcb_cpl.csv)
   - Always preview part orientations in JLCPCB's 3D viewer against [`docs/cpl_rotation_notes.md`](docs/cpl_rotation_notes.md) (`SW1–13`, `J2` West-facing `90°`, `LED1–21` Pin-3 C-corner polarity).
3. **Through-Hole & Mechanical Parts (Self-Solder / Kit)**:
   - Follow [`manufacturing/jlcpcb-kicad/agentpad_s3_tht_mech_bom.csv`](manufacturing/jlcpcb-kicad/agentpad_s3_tht_mech_bom.csv):
     - `SW17`: `Alps EC11E18244AU` (`LCSC C202365`) + `OD ≤ 16 mm` knob
     - `SW18`: `Alps RKJXV122400R` (`LCSC C918854`)
     - `13×` Kailh Choc V2 switches (`PG1353`) + `1×` **Kailh Choc V2 2U PCB-Mount Stabilizer** (`Choc_v2_PCBMountStab_2u`)
     - `3.7 V 2100 mAh` LiPo pack with **2-pin JST-PH (2.0 mm) connector** (verify `+ / -` polarity against `J2` silkscreen before plugging in!).

### Option B — EasyEDA Pro Native Project & Manufacturing Pack (嘉立创 EDA 专业版)

- Import [`hardware/easyeda-pro/AgentPadS3_Rev2_Native.epro2`](hardware/easyeda-pro/AgentPadS3_Rev2_Native.epro2) directly in EasyEDA Pro (`v4.1.128`, 100% native design, ENIG exposed gold area `5.16%` 2-side / `10.32%` 1-side `<= 20%`) for visual inspection, edits, or one-click JLCPCB ordering.
- Native EasyEDA Pro manufacturing outputs are also pre-exported in [`manufacturing/easyeda-pro-native/`](manufacturing/easyeda-pro-native/): [`agentpad_s3_lceda_gerbers.zip`](manufacturing/easyeda-pro-native/agentpad_s3_lceda_gerbers.zip), [`agentpad_s3_lceda_pcb.pdf`](manufacturing/easyeda-pro-native/agentpad_s3_lceda_pcb.pdf), [`agentpad_s3_lceda_smt_bom.csv`](manufacturing/easyeda-pro-native/agentpad_s3_lceda_smt_bom.csv), [`agentpad_s3_lceda_smt_cpl.csv`](manufacturing/easyeda-pro-native/agentpad_s3_lceda_smt_cpl.csv), and [`agentpad_s3_lceda_tht_mech_bom.csv`](manufacturing/easyeda-pro-native/agentpad_s3_lceda_tht_mech_bom.csv).
- Or open [`hardware/kicad/agentpad_s3.kicad_pro`](hardware/kicad/agentpad_s3.kicad_pro) in **KiCad 9.0+**.

---

## Documentation

- [Rev 2.0 Hardware Architecture & Engineering Spec (`docs/DESIGN_SPEC.md`)](docs/DESIGN_SPEC.md)
- [Rev 2.0 Final Delivery & Ordering Summary (`docs/REV2_FINAL_DELIVERY.md`)](docs/REV2_FINAL_DELIVERY.md)
- [10-Specialist Independent Audit Report (`docs/AUDIT_REPORT_10AGENT.md`)](docs/AUDIT_REPORT_10AGENT.md)
- [CPL Rotation & Polarity Verification Notes (`docs/cpl_rotation_notes.md`)](docs/cpl_rotation_notes.md)
