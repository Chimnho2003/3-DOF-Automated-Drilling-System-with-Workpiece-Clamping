# 3-DOF Automated Drilling System with Workpiece Clamping

**Graduation project · Mechatronics Engineering · Thai Nguyen University of Technology (2025)**

A three-degree-of-freedom (3-DOF) X-Y-Z drilling machine with automatic pneumatic workpiece clamping, controlled by a programmable logic controller (PLC). The operator enters hole coordinates and depth on a touch-screen human-machine interface (HMI). The machine then homes, clamps, positions, drills, retracts and releases the part without manual intervention.

<p align="center">
  <img src="media/demo.gif" alt="Machine running an automatic drilling cycle (6x speed)" width="640"><br>
  <em>Automatic drilling cycle, 6× speed. Full video: <a href="media/Operating_Video_preview.mp4">compressed (10 MB)</a> · <a href="media/Operating_Video.mp4">original 720p (76 MB)</a></em>
</p>

| 📄 Thesis (English) | 📊 Slides | ⚙️ Operating flow | 🧩 PLC / HMI code | 📐 Computer-aided design (CAD) |
|---|---|---|---|---|
| [PDF](docs/Thesis_3DOF_Automated_Drilling_System_EN.pdf) · [DOCX](docs/Thesis_3DOF_Automated_Drilling_System_EN.docx) | [PDF](docs/Presentation_Slides_EN.pdf) | [Operating_Flow.md](docs/Operating_Flow.md) | [code/](code/) | [3D parts](cad/3d/stl/) · [wiring diagrams](cad/2d/pdf/) |

---

## The machine

<table>
  <tr>
    <td width="33%"><img src="docs/images/machine_overview.jpg" alt="Complete 3-axis drilling machine"></td>
    <td width="33%"><img src="docs/images/machine_and_control_panel.jpg" alt="Machine with electrical control panel"></td>
    <td width="33%"><img src="docs/images/pneumatic_vise_clamping.jpg" alt="Pneumatic vise clamping the workpiece"></td>
  </tr>
  <tr>
    <td align="center"><sub>Aluminum-profile frame, X-Y table and Z drilling head</sub></td>
    <td align="center"><sub>Electrical panel: PLC, stepper drivers, relays, terminal blocks</sub></td>
    <td align="center"><sub>Pneumatic vise with 3D-printed jaws</sub></td>
  </tr>
</table>

## Key features

- **3-axis positioning:** three stepper motors drive T8 lead screws on Ø10 mm guide rods, scaled at 200 pulses per mm on X and Y and 267 pulses per mm on Z.
- **Automatic clamping:** a pneumatic slide cylinder closes the vise before drilling and opens it at the end of the cycle.
- **Two-speed drilling:** fast Z approach at 600 Hz, then slow feed at 100 Hz to the set depth. The spindle reverses during the retract.
- **Spindle speed monitoring:** a 100 PPR (pulses per revolution) encoder on high-speed counter `C251` measures the spindle speed in rpm and its direction.
- **Two axes on one pulse output:** X and Y share the PLC's pulse output `Y000`, and the enable lines select the active driver. This works around the FX1N's two pulse outputs.
- **Safety:** six travel-limit sensors and a STOP button latch a system-stop relay that blocks all motion. Every cycle starts by homing all axes.
- **Result:** the drilled-hole position error is under 1 mm on the test workpiece.

## How it works

```mermaid
flowchart TD
    A["Operator enters X, Y, Z and depth on the HMI"] --> B["START"]
    B --> C["Home X, Y, Z axes, then clamp the workpiece"]
    C --> D["Move the table to X, Y"]
    D --> E["Z fast approach (600 Hz)"]
    E --> F["Spindle forward, slow feed to depth (100 Hz)"]
    F --> G["Spindle reverse, retract Z"]
    G --> H["Home Z, Y, X and release the clamp"]
    H --> I(["Cycle complete"])
```

The full rung-by-rung flow is in [`docs/Operating_Flow.md`](docs/Operating_Flow.md). It covers the input/output (I/O) map, step relays, homing, safety interlocks, JOG mode and the encoder speed calculation.

## HMI

<p align="center"><img src="docs/images/hmi_screen.jpg" alt="GOT2000 HMI screen" width="560"></p>

Screen labels (Vietnamese → English): *Toạ độ X/Y/Z đặt* = set X/Y/Z (mm) · *Độ sâu đặt* = drilling depth (mm) · *Tốc độ khoan* = spindle speed (rpm) · *Khoan thuận / ngược* = spindle forward / reverse · *Operating / Error* = status lamps · *Limit X±, Y±, Z±* = travel-limit indicators · *Jog X±, Y±, Z±* = manual jog.

## Tech stack

| Area | Tools / hardware |
|---|---|
| Mechanical design | Siemens NX 12 (`.prt`), STL export, fused deposition modelling (FDM) 3D printing (G-code) |
| Electrical design | AutoCAD (`.dwg`) wiring diagrams |
| PLC | Mitsubishi FX1N-40MT, GX Works2, ladder logic (`DZRN`, `DPLSY`, high-speed counter) |
| HMI | Mitsubishi GOT2000, GT Designer 3 |
| Actuators | 3 × NEMA 23 stepper motors + drivers, 795 direct current (DC) spindle motor, Airtac 5/2 valve + slide cylinder |
| Sensors | 9 × U-shaped optical sensors (home + limits), 100 PPR incremental encoder, emergency stop |

## Repository structure

```text
.
├── README.md
├── docs/
│   ├── Thesis_3DOF_Automated_Drilling_System_EN.docx / .pdf   # full thesis (English)
│   ├── Presentation_Slides_EN.pdf                             # defence slides (English)
│   ├── Operating_Flow.md                                      # PLC operating flow (Mermaid)
│   └── images/                                                # README photos
├── media/
│   ├── demo.gif                     # 6x time-lapse preview
│   ├── Operating_Video_preview.mp4  # compressed 480p, 10 MB
│   └── Operating_Video.mp4          # original 720p, 76 MB
├── code/
│   ├── plc/
│   │   ├── Main_Program.gxw         # final control program (GX Works2, 25 Dec 2025)
│   │   └── printout/                # ladder printout (PDF, 18 Dec 2025)
│   └── hmi/                         # GT Designer 3 workspace
└── cad/
    ├── 3d/
    │   ├── nx-prt/                  # Siemens NX parts 13–21
    │   ├── stl/                     # STL meshes (3D preview on GitHub)
    │   └── GCode_3D_Printed_Parts.zip
    └── 2d/
        ├── dwg/                     # AutoCAD wiring diagrams
        └── pdf/                     # A3 PDF exports
```

## How to open the files

| File type | Software |
|---|---|
| `.stl` | GitHub's built-in 3D viewer, or any slicer (Cura, PrusaSlicer) |
| `.prt` | Siemens NX 12 or newer |
| `.gxw` | Mitsubishi GX Works2 |
| HMI workspace | Mitsubishi GT Designer 3: open `code/hmi/workspacelist.xml` |
| `.dwg` | AutoCAD, or the free Autodesk DWG TrueView |
| `.gcode` | Unzip `cad/3d/GCode_3D_Printed_Parts.zip`, then load into the printer or a G-code viewer |

## 3D-printed parts

The nine custom parts of the machine were modelled in Siemens NX and 3D-printed. Each part has an NX model, an STL mesh and its printer G-code (zipped).

| No. | Part | Original NX name | Size (mm) |
|---|---|---|---|
| 13 | [Drill bit mount](cad/3d/stl/13_Drill_Bit_Mount.stl) | `13GaMuiKhoanMoiMoi` | 85 × 120 × 15.5 |
| 14 | [Drill motor to Z-axis mount](cad/3d/stl/14_Drill_Motor_to_Z_Axis_Mount.stl) | `14GadongcovatrucZ` | 85 × 120 × 10 |
| 15 | [X-axis table, lower plate](cad/3d/stl/15_X_Axis_Table_Lower_Plate.stl) | `15BantrucXtamduoi` | 140 × 100 × 15.4 |
| 16 | [X-axis table, upper plate](cad/3d/stl/16_X_Axis_Table_Upper_Plate.stl) | `16BanxoaytrucXtamtren` | 140 × 100 × 18 |
| 17 | [Y-axis table, lower plate](cad/3d/stl/17_Y_Axis_Table_Lower_Plate.stl) | `17BantrucYtamduoi` | 140 × 100 × 15.4 |
| 18 | [Y-axis table, upper plate](cad/3d/stl/18_Y_Axis_Table_Upper_Plate.stl) | `18BanxoaytrucYtamtren` | 140 × 100 × 18 |
| 19 | [Z-axis to Y-axis mounting plate](cad/3d/stl/19_Z_Axis_to_Y_Axis_Mounting_Plate.stl) | `19GatrucZvaotrucY` | 55 × 245 × 15 |
| 20 | [Vise fixed jaw](cad/3d/stl/20_Vise_Fixed_Jaw.stl) | `20MaTinhEto` | 150 × 41 × 60 |
| 21 | [Vise movable jaw](cad/3d/stl/21_Vise_Movable_Jaw.stl) | `21MaDongEto` | 150 × 48 × 60 |

## Wiring diagrams

| Drawing | DWG | PDF | Original name |
|---|---|---|---|
| Power supply wiring | [dwg](cad/2d/dwg/Power_Supply_Wiring.dwg) | [pdf](cad/2d/pdf/Power_Supply_Wiring.pdf) | `daunoiNguondien` |
| PLC wiring (FX1N-40MT) | [dwg](cad/2d/dwg/PLC_Wiring.dwg) | [pdf](cad/2d/pdf/PLC_Wiring.pdf) | `daunoiPLC` |
| Sensor wiring | [dwg](cad/2d/dwg/Sensor_Wiring.dwg) | [pdf](cad/2d/pdf/Sensor_Wiring.pdf) | `daunoiCambien` |
| Stepper motor and driver wiring | [dwg](cad/2d/dwg/Motor_and_Driver_Wiring.dwg) | [pdf](cad/2d/pdf/Motor_and_Driver_Wiring.pdf) | `daunoiDongcovaDriver` |

## Notes on untranslated content

- **Text inside images.** Photos, screenshots and drawing title blocks in the thesis keep their Vietnamese labels. All editable text was translated, including the control flowchart (Figure 3.36).
- **AutoCAD drawings (`cad/2d`).** The annotations are in Vietnamese. Key terms: *Sơ đồ đấu nối* = wiring diagram · *Nguồn điện* = power supply · *Cảm biến* = sensor · *Động cơ bước* = stepper motor · *Động cơ khoan* = spindle motor · *Cầu đấu ngõ vào / ngõ ra* = input / output terminal block · *Bơm* = air pump · *Thiết kế / Vẽ / Duyệt* = designed / drawn / approved.
- **PLC device comments.** These are unaccented Vietnamese (e.g. `CHAY TRUC X THUAN` = "run X axis forward"). The English device list is Table 3.2 of the thesis, and the logic is explained in [`docs/Operating_Flow.md`](docs/Operating_Flow.md).
- **Ladder printout.** The PDF printout dates from 18 Dec 2025. The final program (`Main_Program.gxw`, 25 Dec 2025) has one change in the ladder logic: the Z-axis scaling is 267 pulses per mm instead of 200.
- **HMI project.** The screen labels are in Vietnamese (legend above). The folder name `Giao dien` ("Control Interface") is kept because GT Designer references it.

## Author

**Cao Xuân Dương** (Cao Xuan Duong), Mechatronics Engineering, class K57CDT.01
Supervisor: Dr. Đỗ Thế Vinh
