# RP2040 Custom Development Board — 4-Layer PCB

![Top View](docs/render.png)

> **Status:** Design Complete — DRC Clean  
> **Tool:** Altium Designer | **PCB:** 4-Layer, JLCPCB stackup  
> **Revision:** 1.0 | **Date:** April 2026

---

## Overview

Custom RP2040-based development board with Raspberry Pi Pico-compatible pinout (2× 20-pin headers), onboard LiPo charging, USB-C input, 16MB QSPI flash, and precision ADC reference. Designed as a drop-in replacement for the Raspberry Pi Pico with added power management for battery-powered applications.

Key additions over a standard Pico:

- LiPo battery charging via MCP73831 (500mA)
- RT6150B buck-boost regulator — stable 3.3V across full Li-ion discharge range
- USB Type-C connector (instead of Micro-USB)
- USBLC6-2SC6 USB ESD protection
- LM4040-3.0 precision voltage reference for ADC accuracy
- 3 user LEDs + 2 user buttons

---

## Specifications

| Parameter     | Value                             |
| ------------- | --------------------------------- |
| MCU           | RP2040 (dual Cortex-M0+, 133MHz)  |
| Flash         | W25Q128JVSIQ — 16MB QSPI NOR      |
| Clock         | 12MHz crystal (Y1)                |
| Power input   | USB Type-C (5V) or LiPo battery   |
| Charging IC   | MCP73831, 500mA charge current    |
| Regulator     | RT6150B buck-boost → 3.3V         |
| ADC reference | LM4040-3.0 (3.0V, ±0.1%)          |
| USB ESD       | USBLC6-2SC6                       |
| USB series R  | R15, R16 = 27Ω (D+/D−)            |
| Indicators    | D1 (red), D4 (orange), D5 (green) |
| Buttons       | SW1 (user), SW2 (RUN/reset)       |
| Debug         | SWD header P3 (SWCLK, SWDIO, GND) |
| GPIO header   | P1, P2 — Pico-compatible 2×20 pin |
| PCB layers    | 4                                 |
| Target fab    | JLCPCB 4-layer stackup            |

---

## Schematic Blocks

### POWER_INPUT

```
J1 (USB Type-C)
  VBUS ─── F1 (1A fuse) ─── VSYS net
  D+/D− ─── USBLC6-2SC6 (U4, ESD) ─── R15/R16 (27Ω) ─── RP2040 USB_DP/USB_DM
  CC1/CC2 ─── R13/R14 (5.1kΩ → GND)  [USB-C UFP detection]

Q1 (AO3401, P-MOSFET):
  Source ─── VBUS
  Gate   ─── R8 (10kΩ), R9 (10kΩ divider) controlled by RP2040 GPIO24
  Drain  ─── VSYS
  [Manages power path: USB vs battery]

D2, D3 (SS14 Schottky):
  OR-ing diodes between VBUS and VSYS
  Prevents backfeed when switching between sources
```

### BATTERY

```
MCP73831 (U1, SOT-23-5):
  Vdd  ─── VBUS (charges only when USB connected)
  Vbat ─── VBAT+ net ─── battery connector
  Prog ─── R7 (2kΩ → GND)
  [Icharge = 1000 / R7(kΩ) = 500mA]
  Stat ─── R6 (470Ω) ─── D1 (LED red)
  [D1 ON = charging, OFF = full]

C1 (4.7µF): Vdd decoupling
C2 (4.7µF): Vbat bulk cap

R10, R11, R12 (100kΩ): VBUS/VSYS monitoring dividers
GPIO29 (ADC3): reads battery voltage via R1/R2 divider
  R1 = 430kΩ (upper), R2 = 20kΩ (lower)
  Vbat_read = Vbat × R2/(R1+R2) = Vbat × 0.0044
```

### +3V3_REG

```
RT6150B (U2, SOT-23-6 buck-boost):
  VIN  ─── VSYS (3.0–5.5V input range)
  VINA ─── VSYS
  VOUT ─── +3.3V rail ─── C7(4.7µF) + C8(100nF) + C9(100nF) + C10(22uF) + C11(100nF)
  LX1/LX2 ─── L1 (2.2µH) [switching node]
  FB   ─── R3 (100kΩ upper) / R4 (100kΩ lower) voltage divider from VOUT
  EN   ─── 3.3 EN net (RP2040 GPIO via R logic or direct pull-up)
  PS   ─── GND (forced PWM mode for lower ripple)
  EXP  ─── GND (exposed pad, thermal)

Output stable at 3.3V across:
  VSYS = 3.0V (Li-ion discharged) → boost mode
  VSYS = 3.7V (Li-ion nominal) → pass-through
  VSYS = 4.2V (Li-ion full) → buck mode
  VSYS = 5.0V (USB) → buck mode
```

### ANALOG

```
LM4040-3.0 (U3, SOT-23-3):
  POS ─── +3.3 via R5 (2kΩ bias)
  NEG ─── AGND (analog ground)
  Output: ADC_REF = 3.000V ±0.1%

RP2040 ADC_AVDD pin ─── +3.3
AGND: dedicated analog ground net
      connected to power GND at single star point
      prevents digital switching noise from corrupting ADC readings
```

### FLASH_STORAGE

```
W25Q128JVSIQ (U5, SOP-8), 16MB QSPI NOR Flash:
  /CS    ─── RP2040 QSPI_SS_N  (via R18 1kΩ pull-up → +3.3)
  CLK    ─── RP2040 QSPI_SCLK
  DI/IO0 ─── RP2040 QSPI_SD0
  DO/IO1 ─── RP2040 QSPI_SD1
  /WP/IO2─── RP2040 QSPI_SD2
  /HOLD/IO3─ RP2040 QSPI_SD3
  VCC    ─── +3.3 + C20(2.2µF) + C21(100nF) decoupling
  GND    ─── GND

SW1 (Button): one side to QSPI_SS net, one side to GND
[Hold SW1 during power-on → RP2040 enters USB bootloader mode]
```

### RP2040_CORE

```
RP2040 (U6, QFN-56):

Power pins (each decoupled individually):
  IOVDD (×5 pins) ─── +3.3, 100nF per pin (C14,C22,C23,C24,C28)
  DVDD  (×2 pins) ─── +1.1 (VREG_VOUT), 100nF per pin (C15,C29)
  VREG_VIN        ─── +3.3 + C12(10µF) bulk
  VREG_VOUT       ─── +1.1 (internal LDO output) + C16,C17 (2.2µF each)
  USB_VDD         ─── +3.3 + C18(100nF)
  ADC_AVDD        ─── +3.3 (analog supply)

Crystal (Y1, 12MHz):
  XIN  ─── Y1 Pin3 ─── C26 (15pF → GND)
  XOUT ─── Y1 Pin1 ─── C27 (15pF → GND)
  R20 (1MΩ): XIN → XOUT bias resistor (crystal startup)
  R22 (1kΩ, NO-FIT): optional series resistor (unpopulated by default)
  XR net: crystal routing shield

USB:
  USB_DP ─── R15 (27Ω) ─── ESD ─── J1 D+
  USB_DM ─── R16 (27Ω) ─── ESD ─── J1 D−
  R17 (10Ω): series on USB_DP before R15 for additional damping

GPIO23 ─── R19 (470Ω) ─── D4 (LED orange) ─── GND
GPIO25 ─── R21 (470Ω) ─── D5 (LED green)  ─── GND
GPIO24 ─── R8/R9 network ─── Q1 gate (power path control)
GPIO29 ─── R1/R2 divider ─── battery voltage ADC
```

### CONNECTORS

```
P1 (CON_PICO_1, 20-pin, left side):
  Pin 1–16: GPIO0–GPIO15
  Pin 17–20: GND ×4

P2 (CON_PICO_2, 20-pin, right side):
  Pin 1:  VBUS
  Pin 2:  VSYS
  Pin 3:  GND
  Pin 4:  3.3 EN
  Pin 5:  ADC REF (LM4040 output)
  Pin 6:  GPIO28 (ADC2)
  Pin 7:  AGND
  Pin 8:  GPIO27 (ADC1)
  Pin 9:  GPIO26 (ADC0)
  Pin 10: RUN (reset)
  Pin 11: GPIO22
  Pin 12: GND
  Pin 13: GPIO16
  Pin 14: GPIO17
  Pin 15: GPIO19
  Pin 16: GPIO20
  Pin 17: GPIO21
  Pin 18: GPIO18
  Pin 19: GND
  Pin 20: GPIO16 (repeat — check schematic)

P3 (SWD debug, 3-pin, 2mm pitch):
  Pin 1: SWCLK
  Pin 2: SWDIO
  Pin 3: GND
```

### USER_IO

```
SW2 (RUN button):
  One side ─── RUN net ─── RP2040 RUN pin
  One side ─── GND
  R (pull-up from +3.3 to RUN via resistor on RP2040 internal)
  [Press SW2 → RP2040 resets]

D4 (LED orange, 0603): GPIO23 status
D5 (LED green, 0603):  GPIO25 status
D1 (LED red, 0603):    MCP73831 STAT (charge indicator)
```

---

## Key Design Decisions

### 1. RT6150B Buck-Boost — Stable 3.3V Across All Input Conditions

The board must operate from both USB (5V) and Li-ion battery (3.0–4.2V). A simple LDO would drop out when battery voltage falls below 3.3V + dropout. A standard buck-boost (RT6150B) solves this:

```
Input range: 2.5V–5.5V
Output: 3.3V stable throughout
Ripple target: <30mV at 500mA (from compensation network + L=2.2µH, Cout=22µF)
```

The RT6150B automatically transitions between buck, pass-through, and boost modes as Vin changes — no mode switching logic needed in firmware.

### 2. MCP73831 Charge Current — Sized to 500mA

```
Icharge = 1000 / R7 = 1000 / 2kΩ = 500mA
```

500mA is the USB 2.0 standard current limit — safe to draw from any USB port without requiring USB enumeration or negotiation. Higher charge current would risk tripping the 1A input fuse (F1).

### 3. QSPI Flash Routing — 133MHz Reliability

W25Q128 operates at up to 133MHz in Quad I/O mode. At this speed, skew between QSPI_SD0–SD3 and QSPI_SCLK causes data eye closure.

Design target: all 6 QSPI signals (SD0–SD3, SCLK, SS) length-matched to <5 mil skew. Traces routed on L1, reference plane L2 (GND), no vias after RP2040 breakout.

### 4. USB-C CC Resistors for UFP (Device) Mode

```
R13 = R14 = 5.1kΩ pull-down on CC1 and CC2
```

Per USB-C specification, a UFP (device, power sink) must have 5.1kΩ pull-downs on both CC pins. This signals to the host/charger that the board is a device requesting power — without these resistors, USB-C chargers will not supply VBUS.

### 5. USBLC6-2SC6 ESD Protection Architecture

```
USB connector J1
    │
USBLC6-2SC6 (U4)
    │         │
   D+        D−    ← ESD clamp to VBUS and GND
    │         │
  R15(27Ω) R16(27Ω)  ← series termination
    │         │
RP2040 USB_DP/DM
```

ESD protection placed before the series resistors, as close as possible to J1. The USBLC6 clamps ESD transients to VBUS before they reach the RP2040's sensitive USB_DP/DM pins. The 27Ω series resistors then damp any reflections and limit inrush current.

### 6. LM4040-3.0 for Precision ADC Reference

RP2040's internal ADC reference is tied to the 3.3V rail, which has ±2% variation depending on load and RT6150B regulation accuracy. For applications requiring accurate voltage measurement:

```
LM4040-3.0: Vref = 3.000V ±0.1% (vs ±2% from 3V3 rail)
ADC_REF pin exposed on P2 connector
User can connect ADC_REF to RP2040 ADC_AVDD or use as external reference
```

R5 (2kΩ) sets bias current through LM4040: I = (3.3V - 3.0V) / 2kΩ = 150µA — within the 15mA max and above the 100µA minimum for regulation.

### 7. AO3401 P-MOSFET Power Path

```
AO3401 (P-MOSFET, SOT-23):
  Source ─── VBUS (USB 5V)
  Gate   ─── controlled via R8/R9 by RP2040 GPIO24
  Drain  ─── VSYS

When USB connected: GPIO24 logic controls whether VBUS feeds VSYS
When USB absent:    D2/D3 Schottky diodes maintain VSYS from battery
```

This prevents battery drain-back into VBUS when USB is connected, and allows firmware to measure VBUS presence before switching power sources.

---

## BOM

| Ref               | Part         | Value                          | Qty |
| ----------------- | ------------ | ------------------------------ | --- |
| U6                | RP2040       | QFN-56, MCU                    | 1   |
| U5                | W25Q128JVSIQ | SOP-8, 16MB QSPI Flash         | 1   |
| U2                | RT6150B      | SOT-23-6, Buck-boost 3.3V      | 1   |
| U1                | MCP73831/2   | SOT-23-5, LiPo charger         | 1   |
| U4                | USBLC6-2SC6  | SOT-23-6, USB ESD              | 1   |
| U3                | LM4040-3.0   | SOT-23-3, ADC Vref 3.0V        | 1   |
| Q1                | AO3401       | SOT-23, P-MOSFET power path    | 1   |
| J1                | USB Type-C   | TYPE-C-31-M-12, horizontal SMT | 1   |
| Y1                | Crystal      | 12MHz, SMD 4-pin 2.5×2.0mm     | 1   |
| L1                | Inductor     | 2.2µH, L0805                   | 1   |
| D1                | LED          | Red 0603 (charge status)       | 1   |
| D4                | LED          | Orange 0603 (GPIO23)           | 1   |
| D5                | LED          | Green 0603 (GPIO25)            | 1   |
| D2,D3             | SS14         | DO-214AC, Schottky OR-ing      | 2   |
| F1                | Fuse         | 1A, FUSE0805                   | 1   |
| SW1,SW2           | Button       | Tact 2-pin SMD                 | 2   |
| P1,P2             | Header 20    | 2.54mm, Pico-compatible        | 2   |
| P3                | Header 3     | 2.0mm, SWD debug               | 1   |
| C5,C10            | Electrolytic | 22µF, 1206                     | 2   |
| C7,C13,C19        | Electrolytic | 4.7µF, 1206                    | 3   |
| C12               | Electrolytic | 10µF, 1206                     | 1   |
| C20               | Electrolytic | 2.2µF, 1206                    | 1   |
| C1,C2             | Ceramic      | 4.7µF, 0603                    | 2   |
| C16,C17           | Ceramic      | 2.2µF, 0603                    | 2   |
| C26,C27           | Ceramic      | 15pF, 0603                     | 2   |
| (others)          | Ceramic      | 100nF, 0603                    | 16  |
| R1                | Resistor     | 430kΩ, 0603                    | 1   |
| R2                | Resistor     | 20kΩ, 0603                     | 1   |
| R3,R4,R10,R11,R12 | Resistor     | 100kΩ, 0603                    | 5   |
| R5,R7             | Resistor     | 2kΩ, 0603                      | 2   |
| R6,R19,R21        | Resistor     | 470Ω, 0603                     | 3   |
| R8,R9             | Resistor     | 10kΩ, 0603                     | 2   |
| R13,R14           | Resistor     | 5.1kΩ, 0603                    | 2   |
| R15,R16           | Resistor     | 27Ω, 0402                      | 2   |
| R17               | Resistor     | 10Ω, 0805                      | 1   |
| R18               | Resistor     | 1kΩ, 0805                      | 1   |
| R20               | Resistor     | 1MΩ, 0603                      | 1   |
| R22               | Resistor     | 1kΩ, 0603 (NO-FIT)             | 1   |

---

## 4-Layer Stackup (JLCPCB)

```
L1 — Signal + Power (1 oz)    ← top routing, USB D+/D−, QSPI
L2 — GND plane (0.5 oz)       ← continuous reference plane
L3 — Power plane (0.5 oz)     ← 3.3V polygon pour
L4 — Signal (1 oz)             ← bottom routing, decoupling caps
```

**Crystal keepout:** No copper pour within 3mm of Y1. Crystal traces on L1, shielded by GND vias on both sides.

**USB routing:** D+/D− on L1, no vias, uninterrupted GND plane L2 beneath. Series resistors R15/R16 placed within 5mm of U4 ESD.

**QSPI routing:** All 6 signals on L1, length-matched, GND reference L2.

**VREG_VOUT (1.1V):** C16, C17 (2.2µF each) placed within 1mm of RP2040 VREG_VOUT pins — mandatory per RP2040 datasheet.

---

## Pinout (Pico-Compatible)

| P1 Pin | Signal | P2 Pin | Signal         |
| ------ | ------ | ------ | -------------- |
| 1      | GPIO0  | 1      | VBUS           |
| 2      | GPIO1  | 2      | VSYS           |
| 3      | GND    | 3      | GND            |
| 4      | GPIO2  | 4      | 3.3 EN         |
| 5      | GPIO3  | 5      | ADC REF (3.0V) |
| 6      | GPIO4  | 6      | GPIO28/ADC2    |
| 7      | GPIO5  | 7      | AGND           |
| 8      | GND    | 8      | GPIO27/ADC1    |
| 9      | GPIO6  | 9      | GPIO26/ADC0    |
| 10     | GPIO7  | 10     | RUN            |
| 11     | GPIO8  | 11     | GPIO22         |
| 12     | GPIO9  | 12     | GND            |
| 13     | GND    | 13     | GPIO16         |
| 14     | GPIO10 | 14     | GPIO17         |
| 15     | GPIO11 | 15     | GPIO19         |
| 16     | GPIO12 | 16     | GPIO20         |
| 17     | GPIO13 | 17     | GPIO21         |
| 18     | GND    | 18     | GPIO18         |
| 19     | GPIO14 | 19     | GND            |
| 20     | GPIO15 | 20     | GPIO16         |

---

## Files

| File                     | Description              |
| ------------------------ | ------------------------ |
| `schematic.pdf`          | Full schematic — Rev 1.0 |
| `docs/layout_top.png`    | Layout — top (PCB1)      |
| `docs/layout_bottom.png` | Layout — bottom (PCB2)   |
| `docs/render`            | 3D renders of the PCB    |

---

## Getting Started

**Boot into USB bootloader:**

1. Hold SW1 (BOOTSEL button)
2. Press SW2 (RUN/reset) then release
3. Release SW1
4. RP2040 appears as USB mass storage device
5. Drag-and-drop `.uf2` firmware file

**SWD debugging:**
Connect debugger to P3 (SWCLK, SWDIO, GND) — compatible with Raspberry Pi Debug Probe, J-Link, or any SWD-capable debugger.

---

## Tools Used

- Altium Designer 24
- JLCPCB 4-layer stackup + impedance calculator
- RP2040 Hardware Design Guide (Raspberry Pi Ltd)

---

_Design by Hoang Le Trung Kien — HCMUT Electronics & Communication Engineering_
"# RP2040_Module" 
