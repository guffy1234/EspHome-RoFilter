# Nautilus — Reverse Osmosis Controller (ESP32 + ESPHome)

This project reverse-engineers the original **Nautilus** Arduino Nano / FLProg Reverse Osmosis (RO) controller to understand its hydraulic and membrane-care algorithms, and serves as the foundation for designing a **modern ESP32 (ESP32-C3 / C6 / S3) + ESPHome** replacement controller.

## Project Goal

1. **Understand the Legacy Controller:** Reconstruct the exact control logic, timing parameters, fault protections, and TDS linearization from the original FLProg program and manual (`legacy/` → `docs/`).
2. **Design a Modern ESP32 + ESPHome Controller:**
   - Clean, deterministic state machine with all legacy v0.3 safety bugs fixed.
   - Native **ESPHome** & **Home Assistant** integration (real-time status, TDS, fill time, error alerts, configurable flush timings, remote diagnostics, OTA updates).
   - Modern ESP32 hardware (C3/C6/S3 family) with MOSFET valve/pump drivers, opto/ESD-protected sensor inputs, and optional local I2C display.

## Core RO Controller Features

- **MOSFET Valve & Pump Control** — Silent, wear-free switching of the inlet solenoid/booster pump and membrane flush/drain solenoid.
- **Automated Membrane Care (2x+ lifespan)**
  - **1-minute anti-chatter debounce** before starting a fill cycle.
  - **Pre-fill & periodic in-fill flushing** (10 s every 10–11 min during filling).
  - **Post-fill rinse** (40–45 s after the tank reaches full pressure).
  - **Standby (idle) flush** (8–10 s every 60 min while idle).
  - **2-second hydraulic pulse ("water hammer")** — inlet/pump opens 2 s before the drain valve to build pressure and agitate the membrane surface.
- **Safety & Diagnostics**
  - `Error 911` — Dual-channel leak detection (latched shutdown until explicit reset / power cycle).
  - `Error 01` — Mains water loss / low supply pressure (`LPS`).
  - `Error 02` — Clogged pre-filter warning (< 1 atm before booster pump while running).
  - `Error 10` — Short-cycling protection (> 6 starts within 10–20 min, latched).
  - `Error 18` — Continuous fill timeout (180 min, latched).
  - `Error 60` / `Error 11` — High TDS warning (>= 60 ppm) and membrane rupture (>= 100 ppm), enabled after 5 min of filling.
- **Persistent Telemetry** — Lifetime fill cycles and operating hours (flash/NVS & Home Assistant).

## Documentation

- **[Reconstructed Algorithm & Flowcharts](docs/Nautilus_Algorithm.md)** — Complete system architecture, ISO 5807 Mermaid flowcharts, timing comparison (`FLProg v0.3` vs `NAU-1.2`), error priority table, and code audit of legacy FLProg bugs.
- **[Legacy User Manual (NAU-1.2, Russian)](docs/NAU-1.2.md)** — Markdown conversion of the original Word manual ([`legacy/docs/NAU-1.2.docx`](legacy/docs/NAU-1.2.docx)).

## Repository Structure

```text
Nautilus/
├── README.md                    # Project overview & ESP32/ESPHome roadmap
├── AGENTS.md                    # Engineering & AI agent guidelines
├── CLAUDE.md                    # Claude Code entrypoint (references AGENTS.md)
├── docs/
│   ├── Nautilus_Algorithm.md    # Reconstructed algorithm & Mermaid diagrams
│   └── NAU-1.2.md               # Converted legacy manual (Markdown)
└── legacy/
    ├── docs/
    │   └── NAU-1.2.docx         # Original Arduino/Nautilus Word manual
    ├── hardware/
    │   └── nautilus V-0.3_NANO+I2C(универсальная для 03-02) .lay6   # Legacy Sprint-Layout 6 PCB
    └── flprog/
        ├── Nautilus-0,3.flp.txt             # Original FLProg project (Nokia 5110 LCD)
        └── Nautilus-0,3_1575280986.flp.txt  # Variant with disabled HD44780 network
```
