# AGENTS.md — Nautilus Project Guide

This file provides context, conventions, and safety invariants for AI coding agents and contributors working on the **Nautilus** Reverse Osmosis (RO) controller repository.

## Project Context & Target Platform

- **Origin (`legacy/`):** The original Nautilus controller was built on an Arduino Nano (ATmega328P) with visual logic authored in **FLProg** (SIXX XML `.flp` files in `legacy/flprog/`), a Sprint-Layout 6 PCB (`legacy/hardware/`), and a Russian user manual (`legacy/docs/NAU-1.2.docx`).
- **Target Architecture:** Design and build a modern replacement controller based on **ESP32 (ESP32-C3 / C6 / S3, etc.)** running **ESPHome** (with Home Assistant integration, OTA updates, clean YAML/C++ components, and all legacy v0.3 safety bugs fixed).
- **Authoritative Algorithm Spec:** [`docs/Nautilus_Algorithm.md`](docs/Nautilus_Algorithm.md).

## Repository Layout

- `docs/Nautilus_Algorithm.md` — **Primary technical specification** (legacy pinout, ISO 5807 flowcharts, timing table, error priority, and legacy FLProg bug audit).
- `docs/NAU-1.2.md` — Converted Russian legacy user manual.
- `legacy/flprog/` — Original FLProg source files (read-only historical reference).
- `legacy/hardware/` — Original Arduino Nano Sprint-Layout 6 PCB (`.lay6`, read-only reference).
- `legacy/docs/` — Original `NAU-1.2.docx` manual (read-only reference).

## Legacy Signal Semantics (Reference for ESP32 Port)

When mapping signals to ESP32 GPIOs, preserve these logical semantics (adapting voltage levels to 3.3 V with appropriate input protection and MOSFET gate drivers):

| Signal | Legacy Nano Pin | Active Logic |
| :--- | :---: | :--- |
| `HPS` (Tank High-Pressure Switch) | `D11` (`INPUT_PULLUP`) | `1` = Tank needs water, `0` = Tank FULL |
| `LPS` (Mains Low-Pressure Switch) | `D10` (`INPUT_PULLUP`) | `1` = Water OK, `0` = No water (`Error 01`) |
| `Pre-Filter Switch` (`Чек картридж`) | `D1` (v0.3) / Analog (variant) | `0` while pumping = Clogged (`Error 02`) |
| `Leak Sensors` | `D12` OR `A1` (`INPUT_PULLUP`) | `1` = Leak (`Error 911`, latched) |
| `TDS Probe` | `A0` (Analog) | Filtered & piecewise-linearized to ppm |
| `Inlet Valve + Booster Pump` | `D8` (MOSFET) | `1` = ON |
| `Flush / Drain Valve` | `D9` (MOSFET) | `1` = ON (delayed 2 s after flush request) |
| `Buzzer` | `D13` | `1` = Beep |

## Critical Safety Invariants (Must Enforce in ESPHome / ESP32 Firmware)

When designing the ESP32 + ESPHome controller, **fix** these known bugs from `legacy/flprog/Nautilus-0,3.flp.txt`:

1. **Standby Flush MUST Respect Faults:** In legacy v0.3, the 60-minute standby flush bypassed the fault/leak interlock. New firmware **must** gate *all* valve outputs (including standby flush) behind `Error 911` (Leak), `Error 01` (No Water), `Error 18` (Timeout), and `Error 10` (Cycling).
2. **Latched Critical Errors:** `Error 911` (Leak), `Error 18` (180-min Timeout), and `Error 10` (Short-Cycling) must stay **latched until explicit reset or power cycle** (matching `NAU-1.2.md`). Do not reproduce the v0.3 quirk where `Error 18` cleared after 40 s or `Error 10` cleared after 10 min.
3. **2-Second Hydraulic Pulse Delay:** Whenever a flush cycle starts, the Inlet Valve + Pump turns ON first, and the Flush/Drain Valve opens **2 seconds later** to create the membrane-agitating pressure pulse.
4. **Autonomous Local Operation:** All safety interlocks, timers, flushing sequences, and fault latches must run **locally on the ESP32** (never depend on Wi-Fi or Home Assistant connectivity to shut off valves).
5. **Fail-Safe Boot & Strapping Pins:** Choose ESP32 GPIOs that default safe (LOW / valves OFF) at boot/reset, avoiding strapping pins that glitch HIGH during startup.
6. **Ignore Dead Legacy Variables:** Do not port unused v0.3 remnants (`Кнопка +`/`-`, `Error 50` liter resource, `горячая вода` temperature flag, duplicate leak buzzer paths).

## Documentation & Diagram Conventions

- Use **relative Markdown links** (no local `file:///` paths) so links render cleanly on GitHub.
- For Mermaid diagrams:
  - Lead with a **high-level overview** before detailed subroutines.
  - Split complex logic into **small, focused diagrams** (~8–15 nodes each).
  - Use **traditional ISO 5807 flowchart shapes** via Mermaid v11.3+ syntax (`@{ shape: hex }`, `@{ shape: display }`, `@{ shape: delay }`, `([...])`, `[[...]]`, `{...}`, `[/.../]`, `[(...)]`).
  - Avoid raw HTML tags (`<br/>`) inside Mermaid node labels; use `\n` inside quoted strings.
