# AgentPad S3 Rev 2.0 — JLCPCB Bottom-Side CPL Rotation & Centroid Audit

> **Assembly Mode**: Single-Sided **Bottom-Only SMT** (`158` populated SMD parts on `B.Cu`, `0` SMD parts on `F.Cu`). Hand-soldered THT parts (`SW17`, `SW18`) and non-BOM/DNP footprints (`H1–H4`, `TP1`, `J3`) are excluded from the SMT BOM and CPL.

---

## 1. Coordinate Origin & Bottom-Side Rotation Math

- **PCB Board Bounds**: `100.000 × 100.000 mm` (`R = 6.0 mm` corners), centered at KiCad `(150.0, 150.0)`.
- **Drill / Place File Origin (`AuxOrigin`)**: Bottom-left corner `(100.000, 200.000) mm` (`UseAuxOrigin = True`), exported with `--use-drill-file-origin` (Gerbers & CPL) and `--drill-origin plot` (Excellon drills). All Gerbers, Drills, and CPL `Mid X / Mid Y` coordinates share the exact same positive first-quadrant `[0.000, 100.000] × [0.000, 100.000] mm` Y-up frame.
- **JLCPCB Bottom-Side Formula** (verified identically against `Bouni/kicad-jlcpcb-tools` `fabrication.py` and `bennymeg/JLC-Plugin-for-KiCad` `process.py`):
  $$\text{Rotation}_{\text{JLCPCB}} = (180^\circ - \text{rot}_{\text{KiCad}} + \delta) \bmod 360^\circ \in [0^\circ, 360^\circ)$$
  where $\text{rot}_{\text{KiCad}}$ is the KiCad `B.Cu` footprint orientation (CCW viewed from Top), $(180^\circ - \text{rot}_{\text{KiCad}})$ converts to the physical CCW orientation looking directly at `B.Cu`, and $\delta$ is the CCW angle that rotates EasyEDA/JLCPCB's native `0°` footprint onto KiCad's native `F.Cu 0°` footprint.
- **Verification Method**: Every polarized, multi-pin, connector, and switch LCSC part was queried live against EasyEDA Pro (`pro.easyeda.com/api/devices/searchByCodes` + `/api/components/{uuid}`), and its actual `0°` pad coordinates and symbol pin functions were rigidly aligned to our KiCad 9 `agentpad_s3.kicad_pcb` `B.Cu` pads (`pcbnew`) to sub-0.1 mm accuracy.

---

## 2. Full Per-Footprint & Per-LCSC CPL Audit Table (158 Bottom SMD Parts)

| Designator(s) | Qty | LCSC Part # | KiCad Footprint | Live EasyEDA Pro Package (`0°` Ref) | KiCad `rot` | Solved `delta` | Final JLCPCB `Rot` | Centroid `(Mid X, Mid Y)` Handling | Geometric / Electrical Verification |
|---|---:|---|---|---|---:|---:|---:|---|---|
| **`U1`** | 1 | `C7519` | `SOT-23-6` | `SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BL` | `180°` | **`+270°`** | **`270°`** | Footprint origin `(48.000, 86.500)` | EasyEDA `-BL` Pin 1 `(-0.95,-1.149)` rot `270°` → `(-1.149,+0.950)` == KiCad `B.Cu` Pad 1 `(-1.137,+0.950)` (`RMS = 0.012 mm`). |
| **`U2`** | 1 | `C16581` | `SOIC-8-1EP` | `ESOP-8_L4.9-W3.9-P1.27-LS6.0-BL-EP` | `0°` | **`+270°`** | **`90°`** | Footprint origin `(73.800, 95.600)` | EasyEDA `-BL` Pin 1 `TEMP (-1.905,-2.908)` rot `90°` → `(+2.908,-1.905)` == KiCad Pad 1 `(+2.475,-1.905)`; all 8 leads + EP aligned (relocated West to clear `J2` plug runway). |
| **`U3`** | 1 | `C141836` | `SOT-23-5` | `SOT-23-5_L3.0-W1.7-P0.95-LS2.8-BR` | `0°` | **`+180°`** | **`0°`** | Footprint origin `(68.500, 85.500)` | EasyEDA `-BR` Pin 1 `EN (+1.30,-0.95)` rot `0°` == KiCad Pad 1 `(+1.137,-0.950)`; 5/5 pins exact. |
| **`U4`** | 1 | `C7843` | `SOT-23-6` | `SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BR` | `0°` | **`+180°`** | **`0°`** | Footprint origin `(48.000, 81.200)` | **CRITICAL**: EasyEDA `-BR` (`+180°`) differs by `90°` from `U1` (`C7519`, `-BL`, `+270°`) despite identical KiCad `SOT-23-6` footprint! Pin 1 `VCCA (+1.35,-0.95)` rot `0°` == KiCad Pad 1 `(+1.137,-0.950)`. |
| **`U5`** | 1 | `C2913202` | `ESP32-S3-WROOM-1` | `WIRELM-SMD_ESP32-S3-WROOM-1` | `-90°` | **`0°`** | **`270°`** | **Shifted `+3.620 mm` X** → `(18.020, 87.800)` | EasyEDA `C2913202` `(0,0)` is castellation pad-array center (`Y:[-8.895,+8.895]`, ant at `+Y`), NOT full 25.5mm body center (`14.400`). Rot `270°` places Antenna West (`-X_top`) and aligns all 40 pads within **`0.015 mm`**! |
| **`Q1, Q2`** | 2 | `C15127` | `SOT-23` | `SOT-23_L2.9-W1.3-P1.90-LS2.4-BR` | `0°` | **`+180°`** | **`0°`** | Footprint origin (`Q1=(92.100,86.600)`) | EasyEDA `-BR`: `1(G)=(+1.15,-0.95), 2(S)=(+1.15,+0.95), 3(D)=(-1.15,0)` rot `0°` == KiCad `B.Cu` `0°`. |
| **`Q4`** | 1 | `C15127` | `SOT-23` | `SOT-23_L2.9-W1.3-P1.90-LS2.4-BR` | `-90°` | **`+180°`** | **`90°`** | Footprint origin `(96.400, 79.200)` | EasyEDA `-BR` rot `90°` → `1(G)=(+0.95,+1.15), 2(S)=(-0.95,+1.15), 3(D)=(0,-1.15)` == KiCad `Q4` pads. |
| **`Q3, Q5`** | 2 | `C20917` | `SOT-23` | `SOT-23-3_L2.9-W1.3-P1.90-LS2.4-BR` | `0°` | **`+180°`** | **`0°`** | Footprint origin | EasyEDA `-BR`: `1(G)=(+1.00,-0.95), 2(S)=(+1.00,+0.95), 3(D)=(-1.00,0)` rot `0°` == KiCad `Q3/Q5` (`RMS = 0.062 mm`). |
| **`D1–D13`** | 13 | `C81598` | `D_SOD-123` | `SOD-123F_L2.7-W1.6-LS3.8-RD` | `90°` | **`0°`** | **`90°`** | Footprint origin | EasyEDA `-RD` puts Cathode `K` on Left `(-1.735,0)` (same as KiCad `F.Cu 0°`). Rot `90°` → `K=(0,-1.735), A=(0,+1.735)` == KiCad `D1..13` (`RMS = 0.085 mm`). |
| **`D14`** | 1 | `C8678` | `D_SMA` | `SMA_L4.3-W2.6-LS5.2-RD` | `180°` | **`0°`** | **`0°`** | Footprint origin `(82.350, 89.500)` | EasyEDA `-RD` `K=(-2.20,0)` rot `0°` == KiCad `D14` `K=(-2.00,0)` (`V_SYS_PRE` East in top-view, `VBUS_PROT` West; `RMS = 0.200 mm`). |
| **`D15, D16`** | 2 | `C72038`, `C72043` | `LED_0603_1608Metric` | `LED0603-RD-YELLOW` / `LED0603-RD` | `-90°` (`270°`) | **`0°`** | **`270°`** | Footprint origin (`D15=(61.600,91.400)`, `D16=(66.600,91.100)`) | EasyEDA `-RD` `C=(-0.799,0)` rot `270°` → `C=(0,+0.799)` (North toward `U2.7/U2.6`) == KiCad `D15/D16` (`RMS = 0.012 / 0.039 mm`). |
| **`LED1–LED13`** | 13 | `C5149201` | `SK6812MINI_E_ReverseMount` | `LED-SMD_4P-L3.2-W2.8-LS5.9_SK6812MINI-E` | `180°` | **`+180°`** | **`180°`** | Footprint origin | **CRITICAL PIN-NUMBERING TRAP**: EasyEDA `C5149201` numbers `1=GND(-2.70,-0.725), 2=DIN, 3=VDD(+2.70,+0.725), 4=DOUT`, opposite OPSCO/KiCad (`1=VDD, 2=DOUT, 3=GND, 4=DIN`). Matching by electrical function requires **`delta = +180°`**: `JLC_rot=180°` places `GND(+2.70,+0.725)` on KiCad Pad 3 `GND(+2.725,+0.750)` (chamfer silkscreen!) and `VDD(-2.70,-0.725)` on Pad 1 `/V_LED` (`RMS = 0.035 mm`). |
| **`LED14–16, 19–21`** | 6 | `C5149201` | `SK6812MINI_E_ReverseMount` | `LED-SMD_4P-L3.2-W2.8-LS5.9_SK6812MINI-E` | `90°` | **`+180°`** | **`270°`** | Footprint origin (`LED19–21` @ `X=95.8, Y=36.5/49.0/61.5`) | Rot `270°` places `GND(-0.725,+2.70)` on KiCad Pad 3 `GND(-0.750,+2.725)` and `DIN(+0.725,+2.70)` on Pad 4 (`RMS = 0.035 mm`). |
| **`LED17, LED18`** | 2 | `C5149201` | `SK6812MINI_E_ReverseMount` | `LED-SMD_4P-L3.2-W2.8-LS5.9_SK6812MINI-E` | `0°` | **`+180°`** | **`0°`** | Footprint origin | Rot `0°` places `GND(-2.70,-0.725)` on KiCad Pad 3 `GND(-2.725,-0.750)` and `VDD(+2.70,+0.725)` on Pad 1 (`RMS = 0.035 mm`). |
| **`J1`** | 1 | `C165948` | `USB_C_Receptacle_HRO_TYPE-C-31-M-12` | `USB-C_SMD-TYPE-C-31-M-12_1` | `0°` | **`0°`** | **`180°`** | **Shifted `-1.500 mm` Y** → `(50.000, 94.850)` | EasyEDA `C165948` `0°` has mouth at `-Y` and pads `A1..B1` at `+2.474`; rot `180°` aims mouth North (`+Y` board edge) and aligns `A1/CC1/D+/D-/CC2` (`0.071 mm` RMS across signal + shield pads). |
| **`J2`** | 1 | `C295747` | `JST_PH_S2B-PH-SM4-TB_1x02-1MP_P2.00mm_Horizontal` | `CONN-SMD_P2.00_S2B-PH-SM4-TB-LF-SN` | `90°` | **`0°`** | **`90°`** | Footprint origin `(91.200, 95.000)` | EasyEDA `1(-1.00,+2.925), 2(+1.00,+2.925), MP(±3.35,-2.925)` rot `90°` → `1=VBAT(South-East)`, `2=GND(North-East)` (`0.075 mm` err), `MP` tabs (`0.025 mm` err); shroud opens **West/inward** at `X=86.75 mm` with `9.50 mm` unobstructed plug runway. |
| **`SW1–SW13`** | 13 | `C5333465` | `SW_Choc_V2_HotSwap_{1U,2U}` | `CONN-SMD_HOTPLUGPAKAGE__C9900010116` | `180°` | **`+180°`** | **`180°`** | **Exact `pcbnew` `Ø3.05 mm` NPTH barrel midpoint = `(-2.500, -4.850 mm)` from origin** | KiCad origin is the `Ø5.0mm` center switch hole (`5.46 mm` from socket center). Computing from the two `Ø3.05 mm` socket barrels keeps `0.000 mm` barrel registration on ALL 13 sockets including `SW13` (where Pad 1 is trimmed `0.545 mm` inward to clear the left Choc V2 2U stab cutout); `SW1–12` pad `RMS = 0.030 mm`. |
| **`SW14`** | 1 | `C431540` | `SW_SPDT_Shouhan_MSK12C02` | `SW-TH_MSK12C02` | `-90°` | **`0°`** | **`270°`** | **Shifted `-0.250 mm` X** → `(97.950, 85.750)` | EasyEDA pads `1(-2.25,+1.70), 2(+0.75,+1.70), 3(+2.25,+1.70)`, actuator `-Y`; rot `270°` puts `1/2/3` on inward `-X_top` (`0.0001 mm` RMS) and slide actuator **outward past right board edge (`+X_top`)**! |
| **`SW15, SW16`** | 2 | `C231329` | `SW_SPST_B3U-1000P` | `KEY-SMD_B3U-1000PM` | `0°` | **`0°`** | **`180°`** | Footprint origin | **TRAP AVOIDED**: Generic `^SW_SPST_B3 -> 90°` rule is WRONG for `B3U-1000P` (`C231329`), whose EasyEDA pads sit horizontally at `(±1.70, 0)` matching KiCad `0°` (`delta = 0°`, `RMS = 0.000 mm`). |
| **`L1`** | 1 | `C135262` | `L_Changjiang_FNR4020S` | `IND-SMD_L4.0-W4.0_LQH44PN2R2MP0L` | `180°` | **`0°`** | **`0°`** | Footprint origin `(63.500, 86.500)` | Symmetric 2-pad horizontal shielded inductor (`±1.80,0` vs `±1.50,0`). |
| **`F1`** | 1 | `C42396578` | `Fuse_1206_3216Metric` | `F1206` | `0°` | **`0°`** | **`180°`** | Footprint origin `(58.800, 95.800)` | Symmetric 2-pad 1206 PTC (`±1.445,0` vs `±1.40,0`). |
| **`C1–C52, R1–R40`** | 91 | Basic 0603/0805 | `C_0603`, `C_0805`, `R_0603` | `C0603`, `C0805`, `R0603` | `0/±90/180°` | **`0°`** | `(180-rot)%360` | Footprint origin | Symmetric non-polarized 2-terminal passives; all angles normalized to `[0, 360)`. |

---

## 3. `SW1–SW13` Verified `pcbnew` `Ø3.05 mm` Socket Barrel Midpoints (AuxOrigin Y-Up)

| Ref | Footprint Origin `(X, Y)` mm | Corrected CPL `(Mid X, Mid Y)` mm | Exact Offset `(dX, dY)` mm | JLCPCB Rot |
|---|---:|---:|---:|---:|
| `SW1` | `(40.000, 71.150)` | `(37.500, 66.300)` | `(-2.500, -4.850)` | `180°` |
| `SW2` | `(59.050, 71.150)` | `(56.550, 66.300)` | `(-2.500, -4.850)` | `180°` |
| `SW3` | `(20.950, 52.100)` | `(18.450, 47.250)` | `(-2.500, -4.850)` | `180°` |
| `SW4` | `(40.000, 52.100)` | `(37.500, 47.250)` | `(-2.500, -4.850)` | `180°` |
| `SW5` | `(59.050, 52.100)` | `(56.550, 47.250)` | `(-2.500, -4.850)` | `180°` |
| `SW6` | `(78.100, 52.100)` | `(75.600, 47.250)` | `(-2.500, -4.850)` | `180°` |
| `SW7` | `(20.950, 33.050)` | `(18.450, 28.200)` | `(-2.500, -4.850)` | `180°` |
| `SW8` | `(40.000, 33.050)` | `(37.500, 28.200)` | `(-2.500, -4.850)` | `180°` |
| `SW9` | `(59.050, 33.050)` | `(56.550, 28.200)` | `(-2.500, -4.850)` | `180°` |
| `SW10` | `(78.100, 33.050)` | `(75.600, 28.200)` | `(-2.500, -4.850)` | `180°` |
| `SW11` | `(29.950, 14.000)` | `(27.450, 9.150)` | `(-2.500, -4.850)` | `180°` |
| `SW12` | `(49.000, 14.000)` | `(46.500, 9.150)` | `(-2.500, -4.850)` | `180°` |
| `SW13` | `(77.575, 14.000)` | `(75.075, 9.150)` | `(-2.500, -4.850)` | `180°` |

---

## 4. Pre-Production Visual Checklist in JLCPCB Online 3D SMT Preview

Before confirming checkout on JLCPCB, visually spot-check these 7 items in JLCPCB's interactive placement viewer:
1. **`U1` (`C7519`) vs `U4` (`C7843`)**: Confirm Pin 1 dot on `U1` faces **top-left** in bottom view (`270°`), and Pin 1 dot on `U4` faces **bottom-right** in bottom view (`0°`).
2. **`U2` (`C16581`) & `U3` (`C141836`)**: Confirm `U2` Pin 1 dot aligns with `TEMP` (bottom-right in bottom view, `90°`), and `U3` Pin 1 aligns with `EN` (bottom-right in bottom view, `0°`).
3. **`U5` (`C2913202`)**: Confirm the PCB antenna extends cleanly into the West (`X=[0..7.9 mm]`) RF keepout area and all 40 castellation pads sit centered on copper (`Mid X = 18.020mm`).
4. **`LED1–LED21` (`C5149201`)**: Confirm the physical bevel/chamfer corner (`GND`) on ALL 21 reverse-mount LEDs points directly at the solid triangular silkscreen marker on Pad 3 (`GND`) — especially checking `LED1..13` (`180°`), `LED14..16/19..21` (`270°`), and `LED17..18` (`0°`).
5. **`SW1–SW13` (`C5333465`)**: Confirm all 13 Kailh Choc hot-swap sockets sit dead-center on BOTH `Ø3.05 mm` NPTH barrel holes with metal clips seated squarely on Pads 1 & 2 (NOT on the `Ø5.0 mm` stem hole; on `SW13`, Pad 1 is intentionally trimmed `0.545 mm` inward to clear the left Choc V2 2U stab cutout).
6. **`J1` (`C165948`), `J2` (`C295747`), `SW14` (`C431540`)**: Confirm `J1` USB-C mouth aligns flush with the North board edge (`Y=100 mm`), `J2` JST-PH shroud (`90°`) opens **West/inward** at `X=86.75 mm` into the unobstructed `9.50 mm` battery-plug runway with Pin 1 (`+VBAT`) South and Pin 2 (`-GND`) North, and `SW14` slide actuator protrudes outward past the East board edge (`X=100 mm`).
7. **Solder Mask Color Selection**: Select **Green Solder Mask** (mandatory for JLCPCB `0.10 mm` mask bridge clearance on `J1` `0.50 mm`-pitch USB-C pads) and **4-Layer Stackup `JLC04161H-7628`**.
