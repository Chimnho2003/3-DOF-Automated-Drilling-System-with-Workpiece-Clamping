# Operating Flow of the PLC Program

This document describes how the machine runs, rung by rung. It is derived from the ladder program printout of the main GX Works2 project (`code/plc/printout/Ladder_Printout_2025-12-18.pdf`, 18 December 2025). The device names match Table 3.2 of the thesis.

## 1. Control architecture

| Item | Implementation |
|---|---|
| Controller | Mitsubishi FX1N-40MT programmable logic controller (PLC), transistor outputs |
| Axis drive | 3 stepper motors + drivers, pulse/direction/enable interface |
| Pulse outputs | `Y000` = shared pulse train for X **and** Y (PUL1,2), `Y001` = pulse train for Z (PUL3) |
| Axis selection | X and Y share one pulse output. The active driver is chosen with the enable lines `Y005`/`Y006`/`Y007` (ENA1–ENA3), because the FX1N has only two high-speed pulse outputs |
| Direction | `Y012` DIR1 (X), `Y013` DIR2 (Y), `Y004` DIR3 (Z) |
| Scaling | X and Y: 200 pulses per mm (T8 lead screw, 8 mm per revolution → 1,600 pulses per revolution). Z: 267 pulses per mm |
| Homing | `DZRN`/`ZRN` zero-return instruction: 600 Hz search, 200 Hz creep, U-shaped optical home sensors `X002` (X), `X005` (Y), `X010` (Z) |
| Spindle | 795 direct current (DC) motor. `Y002` = forward, `Y003` = reverse (through relays) |
| Pneumatics | `Y010` = air pump, `Y011` = clamping cylinder (5/2 solenoid valve) |
| Speed feedback | 100 pulses per revolution (PPR) A/B encoder on `X000`/`X001`, high-speed counter `C251` |
| HMI | GOT2000 touch panel: set-points `D6`, `D10`, `D14`, `D18`; buttons `M0`, `M1`, `M105`–`M110` |

## 2. Automatic cycle

```mermaid
flowchart TD
    A([Power on]) --> B["HMI: enter X, Y (mm), Z approach (mm) and drilling depth (mm)<br/>PLC converts mm to pulses: ×200 (X, Y), ×267 (Z)"]
    B --> C{"START pressed (M0)<br/>and no STOP / error?"}
    C -- no --> B
    C -- yes --> D["OPERATING latched (M2)<br/>run lamp Y014 ON"]
    D --> E["Home X (M9)<br/>DZRN to sensor X002"]
    E --> F["Home Y (M10)<br/>ZRN to sensor X005<br/>air pump Y010 ON"]
    F --> G["Home Z (M11)<br/>ZRN to sensor X010<br/>clamp cylinder Y011 ON"]
    G --> H["Move X (M12)<br/>DPLSY 600 Hz, D8 pulses"]
    H --> I["Move Y (M13)<br/>DPLSY 600 Hz, D12 pulses"]
    I --> J["Z fast approach (M14)<br/>DPLSY 600 Hz, D16 pulses"]
    J --> K["Spindle forward Y002 (M16)<br/>wait 1 s for speed (T1)"]
    K --> L["Z slow feed = drilling (M15)<br/>DPLSY 100 Hz, D20 pulses"]
    L --> M["Spindle reverse Y003 (M17)<br/>wait 1 s (T2)"]
    M --> N["Z slow retract (M21)<br/>D20 pulses, 100 Hz<br/>then spindle stop (M18)"]
    N --> O["Z fast home (M22), back off 3,200 pulses ≈ 12 mm (M25)<br/>clamp released: Y011 OFF"]
    O --> P["Y home (M23), back off 16 mm (M26)"]
    P --> Q["X home (M24), back off 16 mm (M27)"]
    Q --> R(["Cycle complete (M28)<br/>system stop, ready for next part"])
```

Each step is a set/reset relay (`M9`…`M28`). The pulse instruction's completion flag `M8029` resets the current step and sets the next one, so only one motion is active at a time.

## 3. Safety and stop logic (always active)

```mermaid
flowchart LR
    L1["Limit X- / X+<br/>X003 / X004"] --> E["ERROR (M103)<br/>HMI alarm"]
    L2["Limit Y- / Y+<br/>X006 / X007"] --> E
    L3["Limit Z- / Z+<br/>X011 / X012"] --> E
    S["STOP button (M1)"] --> T["SYSTEM STOP (M104)"]
    E --> T
    C["Cycle complete (M28)"] --> T
    T --> X["Every motion step is blocked by M104<br/>OPERATING (M2) drops out"]
```

## 4. Manual (JOG) mode

| HMI button | Relay | Action |
|---|---|---|
| Jog X+ / X- | `M105` / `M106` | Direction relay `M3`/`M4`, `PLSY` 600 Hz on `Y000` |
| Jog Y+ / Y- | `M107` / `M108` | Direction relay `M5`/`M6`, `PLSY` 600 Hz on `Y000` |
| Jog Z+ / Z- | `M109` / `M110` | Direction relay `M7`/`M8`, `PLSY` 600 Hz on `Y001` |

## 5. Background calculations (scan every cycle, `M8000`)

| Rung | Function |
|---|---|
| 0–53 | **Spindle speed:** `C251` counts encoder pulses. Every 0.1 s (`T0`) the count is moved to `D0` and the counter is reset. Then `D4 = D0 × 60 / 10` = speed in rpm for a 100 PPR encoder. The sign of `D4` gives the direction (`M100`). |
| 54–82 | `D22 = abs(D4)`: absolute speed for the HMI display |
| 83–114 | Set-point scaling: `D8 = D6 × 200`, `D12 = D10 × 200`, `D16 = D14 × 267`, `D20 = D18 × 267` (mm → pulses) |
| 115–128 | Direction indicators on the HMI (`M101` forward, `M102` reverse) |

> **Note.** The ladder printout (`code/plc/printout/`) dates from 18 December 2025 and still shows `K200` for the Z axis. The final project file `code/plc/Main_Program.gxw` (25 December 2025) uses `K267` in rungs 99–114. No other ladder instruction differs between the two versions.
