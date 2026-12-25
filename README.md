# Rover Status Board

A compact, two-layer PCB for visual status indication in robots, rovers, and embedded systems. Designed in KiCad 10, the board uses three independently controlled LEDs to display system readiness, warnings, and faults.

**Revision:** 1.0 · **Design status:** ERC and DRC passed; physical testing pending.

![Rover Status Board – 3D render](images/pcb-render.png)

*3D visualization of the assembled PCB. The generic KiCad LED model is red; the intended physical LED colors are green, yellow, and red.*

## Features

- Three independent, active-high status indicators: **READY**, **WARN**, and **FAULT**
- 3.3 V GPIO interface with a common ground
- Individual 330 Ω current-limiting resistors
- Two-layer PCB with signal routing on F.Cu and a GND plane on B.Cu
- Through-hole (THT) components for easy manual assembly
- Four M3 mounting holes
- Silkscreen labels for status indicators, connector pins, and hardware revision

## Technical Specifications

| Parameter | Specification |
|---|---|
| PCB revision | 1.0 |
| PCB dimensions | 59 × 44.5 mm |
| PCB thickness | 1.6 mm |
| Copper layers | 2 |
| GPIO voltage (design target) | 3.3 V |
| LED diameter | 5 mm |
| Current-limiting resistors | 330 Ω |
| Interface | 1×4 pin header, 2.54 mm pitch |
| Mounting holes | 4 × Ø3.2 mm (M3) |
| Design software | KiCad 10 |

## Hardware Design

### Circuit Overview

The board acts as a passive status indicator module. Each input drives one LED through a dedicated current-limiting resistor. All three LED cathodes share a common ground.

```text
J1.1 RDY ── R1 (330 Ω) ── D1 (Green)  ── GND
J1.2 WRN ── R2 (330 Ω) ── D2 (Yellow) ── GND
J1.3 FLT ── R3 (330 Ω) ── D3 (Red)    ── GND
J1.4 GND ─────────────────────────────── GND
```

A logic HIGH activates the corresponding LED, while a logic LOW turns it off. The board does not contain a microcontroller and requires no onboard firmware or separate supply.

The approximate LED current is calculated as I = (V_GPIO − V_F) / R. For example, a 3.3 V GPIO output and a 2.0 V LED forward voltage give approximately 3.9 mA through a 330 Ω resistor. Actual current depends on the selected LED and controller output characteristics.

### Connector Pinout (J1)

| Pin | Label | Function | LED Color |
|---:|---|---|---|
| 1 | RDY | System ready | Green |
| 2 | WRN | Warning | Yellow |
| 3 | FLT | Fault | Red |
| 4 | GND | Common ground | — |

Pin 1 is identified by the square pad. Connect J1 pin 4 to the controller's GND and pins 1–3 to compatible 3.3 V GPIO outputs.

### PCB Layout

The PCB uses a two-layer stackup:

| Layer | Purpose |
|---|---|
| F.Cu | LED control and resistor signal traces |
| B.Cu | Common GND copper plane |
| F.Silkscreen | Component and connector labels |
| Edge.Cuts | Mechanical board outline |

The mounting holes are non-plated and have a nominal diameter of 3.2 mm.

## Bill of Materials (BOM)

| Reference | Component | Specification | Quantity |
|---|---|---|---:|
| D1 | Green LED | 5 mm, THT | 1 |
| D2 | Yellow LED | 5 mm, THT | 1 |
| D3 | Red LED | 5 mm, THT | 1 |
| R1–R3 | Resistor | 330 Ω, axial THT, DIN0207 footprint | 3 |
| J1 | Pin header | 1×4, 2.54 mm, vertical THT | 1 |

**Total:** 7 electronic components.

H1–H4 are mechanical mounting holes and are not included in the electronic BOM.

## Design Verification

The schematic and final PCB layout were checked using KiCad.

| Check | Result |
|---|---|
| Electrical Rules Check (ERC) | **PASS** — 0 errors, 0 warnings |
| Design Rules Check (DRC) | **PASS** — 0 errors, 0 warnings |
| Unconnected pads | **0** |
| PCB–schematic consistency | **PASS** — 0 issues |

The design has been verified digitally. PCB manufacturing, component assembly, and physical electrical testing have not yet been performed.

## Repository Structure

```text
rover-status-board/
├── images/
│   └── pcb-render.png
├── rover-status-board.kicad_pro
├── rover-status-board.kicad_sch
├── rover-status-board.kicad_pcb
└── README.md
```

| File | Description |
|---|---|
| [KiCad project](rover-status-board.kicad_pro) | Project configuration |
| [Schematic](rover-status-board.kicad_sch) | Electrical circuit |
| [PCB layout](rover-status-board.kicad_pcb) | Board layout, footprints, tracks and copper zones |

## Getting Started

1. Download or clone the repository.
2. Open `rover-status-board.kicad_pro` in KiCad 10.
3. Use the Schematic Editor to view the circuit and PCB Editor to inspect the board.
4. Press `Alt + 3` in PCB Editor to open the 3D Viewer.

Before manufacturing, verify the manufacturer's PCB requirements and the selected component specifications, then export and inspect the Gerber and drill files.
