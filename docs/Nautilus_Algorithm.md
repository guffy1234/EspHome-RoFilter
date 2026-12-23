# Nautilus Reverse Osmosis Controller — Reconstructed Algorithm & Architecture

> **Sources analyzed:**
> - Manual: [NAU-1.2.md](NAU-1.2.md) (converted from [NAU-1.2.docx](../legacy/docs/NAU-1.2.docx))
> - FLProg projects: [`Nautilus-0,3.flp.txt`](../legacy/flprog/Nautilus-0,3.flp.txt) (Nokia 5110 graphic LCD) and [`Nautilus-0,3_1575280986.flp.txt`](../legacy/flprog/Nautilus-0,3_1575280986.flp.txt) (both share identical core control logic across Networks 1–5; the `1575280986` variant also contains a disabled parallel HD44780 LCD network).

---

## 1. Core Concept & Purpose

**Nautilus** is an Arduino Nano (ATmega328P) controller designed for **Reverse Osmosis (RO) water filtration systems equipped with a booster pump**. Instead of mechanical relays, it uses **MOSFETs** for silent, wear-free switching of the inlet solenoid/pump and the membrane flush/drain solenoid.

Its primary goals are:
1. **Extend RO membrane lifespan (2x+)** through automated flushing:
   - **Pre-fill / initial flush** when a fill cycle starts.
   - **Periodic in-fill flushing** during long fill sessions.
   - **Post-fill flushing** after the storage tank reaches full pressure.
   - **Standby (idle) flushing** every 60 minutes while the tank sits full to prevent stagnation and scaling.
   - **2-second hydraulic pulse ("water hammer" / membrane agitation)**: the inlet valve/pump opens 2 seconds *before* the flush/drain valve so pressure builds up and then suddenly releases across the membrane surface.
2. **Protect hardware and home**:
   - **Flood / leak shutdown (`Error 911`)**: dual leak sensor inputs latch the system OFF until power-cycled.
   - **Dry-run / no-water protection (`Error 01`)**: stops the system when mains water pressure is lost.
   - **Pre-filter clog detection (`Error 02`)**: monitors a 1 atm switch before the booster pump while running.
   - **Short-cycling protection (`Error 10`)**: detects rapid on/off cycling (e.g., depleted tank air bladder or faulty pressure switch).
   - **Runaway timeout protection (`Error 18`)**: stops filling if the tank fails to fill within 180 minutes.
3. **Monitor water quality & lifetime statistics**:
   - **Filtered TDS measurement** (enabled only after 5 minutes of continuous filling to ignore stagnant initial permeate) with warning (`Error 60`, TDS >= 60) and membrane-rupture (`Error 11`, TDS >= 100) alerts.
   - **EEPROM logging** of total fill cycles and total operating hours (shown on boot).

---

## 2. Hardware & I/O Pinout (FLProg v0.3)

| Direction | Signal Name (FLProg) | Arduino Pin | Type / Config | Active Logic | Function |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **IN** | `Датчик верхнего давления` (HPS) | **D11** | Digital, `INPUT_PULLUP`, debounce | `1` = Tank needs water<br>`0` = Tank FULL | High-pressure switch on storage tank |
| **IN** | `Датчик низкого давления` (LPS) | **D10** | Digital, `INPUT_PULLUP`, debounce | `1` = Mains pressure OK<br>`0` = No water (`Error 01`) | Low-pressure switch on mains supply |
| **IN** | `Чек картридж` | **D1** *(v0.3)* / **Analog** *(1575280986)* | Digital, debounce | `0` (while running) = Clogged (`Error 02`) | 1 atm pressure switch before booster pump |
| **IN** | `утечка` | **D12** | Digital, debounce | `1` = Leak (`Error 911`) | Leak sensor channel 1 |
| **IN** | `сенсор утечки` | **A1** | Digital-on-Analog, `INPUT_PULLUP`, debounce | `1` = Leak (`Error 911`) | Leak sensor channel 2 (OR-ed with D12) |
| **IN** | `in` (TDS) | **A0** | Analog (0–1023) | Voltage proportional to conductivity | TDS probe input |
| **IN** | `Кнопка +` / `Кнопка -` | **A3** / **A2** | Digital-on-Analog, `INPUT_PULLUP` | *Unused in v0.3* | Legacy buttons for unimplemented liter counter |
| **OUT** | `Клапан входной` | **D8** | Digital (MOSFET) | `1` = ON | Inlet solenoid valve + booster pump |
| **OUT** | `Клапан промывки` | **D9** | Digital (MOSFET) | `1` = ON | Membrane flush / drain solenoid valve |
| **OUT** | `Зуммер` | **D13** | Digital | `1` = Beep | Audible alarm buzzer |
| **UI** | Display | SPI / I2C | `5110_Graph_RUS` *(v0.3)* / HD44780 *(manual v1.2)* | 6 text fields / 2x16 LCD | Status, fill time, TDS, error codes, boot stats |

---

## 3. High-Level Overview

### 3.1 System Architecture (Inputs → Controller → Outputs)

```mermaid
flowchart LR
    subgraph SENSORS ["Inputs (Sensors)"]
        HPS[/"HPS (D11)\nTank Pressure"/]
        LPS[/"LPS (D10)\nMains Pressure"/]
        CHK[/"Pre-Filter Switch\n(1 atm)"/]
        LEAK[/"Leak Sensors\n(D12, A1)"/]
        TDS_IN[/"TDS Probe\n(A0 Analog)"/]
    end

    subgraph MCU ["Nautilus Controller (Arduino Nano)"]
        MAIN[["Main Control Loop"]]
        SAFETY[["Safety & Faults"]]
        DRV[["Valve Driver\n(2s Delay)"]]
        TDS_MOD[["TDS Filter & Scale"]]
        EEP[("EEPROM\nCycles & Hours")]
    end

    subgraph ACT ["Outputs"]
        D8[/"MOSFET D8\nInlet Valve + Pump"/]
        D9[/"MOSFET D9\nFlush Valve"/]
        BUZ[/"Buzzer (D13)"/]
        LCD@{ shape: display, label: "LCD Display" }
    end

    HPS & LPS & CHK & LEAK --> SAFETY
    HPS --> MAIN
    TDS_IN --> TDS_MOD
    SAFETY --> MAIN
    MAIN --> DRV
    MAIN <--> EEP
    DRV --> D8 & D9
    SAFETY & TDS_MOD --> BUZ & LCD
    MAIN --> LCD
```

### 3.2 High-Level Main Loop (Traditional ISO 5807 Flowchart)

Uses Mermaid v11.3+ expanded ISO flowchart shapes (`hex` for preparation/init, `display` for LCD output, `delay` for timers/waits, `[[...]]` for subroutines, `{...}` for decisions, `[/.../]` for I/O). Each major stage is split into a small subroutine in Section 4.

```mermaid
flowchart TD
    START(["Power ON / Reset"]) --> INIT@{ shape: hex, label: "Init I/O & Load EEPROM Stats" }
    INIT --> SPLASH@{ shape: display, label: "Show 5s Boot Splash\n(NAUTILUS-V03, cycles, hours)" }
    SPLASH --> READ[/"Read All Sensors"/]

    READ --> SUB_FAULT[["4.1 Check Safety & Faults"]]
    SUB_FAULT --> D_BLK{"Blocking Fault?\n(Err 911 / 01 / 18 / 10)"}

    D_BLK -->|Yes| OFF_REQ["Inlet = OFF, Flush = OFF"]
    D_BLK -->|No| D_HPS{"Tank Needs Water?\n(HPS = 1)"}

    D_HPS -->|Yes| SUB_FILL[["4.2 Tank Filling &\nIn-Fill Flush"]]
    D_HPS -->|No| SUB_FULL[["4.3 Tank Full:\nPost-Fill & Standby Flush"]]

    OFF_REQ --> SUB_DRV
    SUB_FILL --> SUB_DRV
    SUB_FULL --> SUB_DRV

    SUB_DRV[["4.4 Valve Driver\n(2s Pulse & Anti-Hang)"]] --> SUB_TDS[["4.5 TDS Monitoring"]]
    SUB_TDS --> SUB_EEP[["4.6 Counters & EEPROM"]]
    SUB_EEP --> UI@{ shape: display, label: "Update LCD & Buzzer" }
    UI --> READ
```

### 3.3 Operating Modes (State Diagram)

```mermaid
stateDiagram-v2
    [*] --> IdleFull : Power ON (HPS = 0)
    [*] --> Debounce : Power ON (HPS = 1)

    state "Idle / Tank Full" as IdleFull
    state "Fill Debounce (1 min)" as Debounce
    state "Filling Tank" as Filling
    state "In-Fill Flush (10s)" as InFillFlush
    state "Post-Fill Flush (40s)" as PostFillFlush
    state "Standby Flush (10s)" as StandbyFlush
    state "Fault / Blocked" as Fault

    IdleFull --> Debounce : HPS = 1
    Debounce --> IdleFull : HPS = 0 (< 1 min)
    Debounce --> InFillFlush : HPS = 1 for 1 min
    InFillFlush --> Filling : 10s done
    Filling --> InFillFlush : Every 10 min
    Filling --> PostFillFlush : HPS = 0 (Full)
    InFillFlush --> PostFillFlush : HPS = 0 (Full)
    PostFillFlush --> IdleFull : 40s done
    IdleFull --> StandbyFlush : 60 min idle
    StandbyFlush --> IdleFull : 10s done

    Filling --> Fault : Leak / No Water / Timeout / Cycling
    PostFillFlush --> Fault : Leak / No Water / Timeout / Cycling
    IdleFull --> Fault : Leak / No Water
    Fault --> IdleFull : Cleared (Leak needs reboot)
```

---

## 4. Detailed Subroutines (Split Traditional Flowcharts)

### 4.1 Safety & Fault Checks

```mermaid
flowchart TD
    S1(["Enter Safety Check"]) --> D_LEAK{"Leak Sensor = 1?\n(D12 OR A1)"}
    D_LEAK -->|Yes| LATCH_911["Latch Error 911 (Flood)\n(Power-Cycle Required)"]
    D_LEAK -->|No| D_LPS
    LATCH_911 --> D_LPS

    D_LPS{"Mains Water OK?\n(LPS D10 = 1)"}
    D_LPS -->|No| SET_01["Set Error 01 (No Water)"]
    D_LPS -->|Yes| CLR_01["Clear Error 01"]

    SET_01 --> D_RUN
    CLR_01 --> D_RUN

    D_RUN{"Pump / Inlet Running?\n(D8 = ON)"}
    D_RUN -->|No| CLR_02["Clear Error 02"]
    D_RUN -->|Yes| D_CHK{"Pre-Filter Switch = 0?\n(Pressure < 1 atm)"}
    D_CHK -->|Yes| SET_02["Set Error 02 (Clogged Filter)\n(Warning Only, Does Not Stop)"]
    D_CHK -->|No| CLR_02

    SET_02 --> E1(["Return"])
    CLR_02 --> E1
```

### 4.2 Tank Filling & Periodic In-Fill Flush (`HPS = 1`)

```mermaid
flowchart TD
    S2(["Enter Tank Filling"]) --> RST["Reset 60m Standby Timer\nCancel Post-Fill Flush"]
    RST --> D_DEB{"HPS = 1 Continuously\nfor >= 1 min?"}

    D_DEB -->|No| WAIT@{ shape: delay, label: "1-Min Anti-Chatter Wait\nInlet = OFF, Flush = OFF" }
    WAIT --> E2(["Return"])

    D_DEB -->|Yes| IN_ON["Set Inlet Request = ON"]
    IN_ON --> D_TRIG{"Just Started Filling\nOR 10 min Elapsed?"}

    D_TRIG -->|Yes| START_F@{ shape: delay, label: "Start 10s Flush Timer\nSet Flush Request = ON" }
    D_TRIG -->|No| D_ACT{"10s Flush Timer\nStill Active?"}

    D_ACT -->|Yes| KEEP_F["Keep Flush Request = ON"]
    D_ACT -->|No| OFF_F["Set Flush Request = OFF\n(Normal RO Filtration)"]

    START_F --> E2
    KEEP_F --> E2
    OFF_F --> E2
```

### 4.3 Tank Full: Post-Fill & Standby Flush (`HPS = 0`)

```mermaid
flowchart TD
    S3(["Enter Tank Full"]) --> RST_F["Reset Fill Latch &\n1-min Debounce Timer"]
    RST_F --> D_PF{"Post-Fill Flush Active?\n(< 40s Since Tank Full)"}

    D_PF -->|Yes| DO_PF@{ shape: delay, label: "40s Post-Fill Rinse\nInlet = ON, Flush = ON" }
    DO_PF --> E3(["Return"])

    D_PF -->|No| D_60{"Tank Full Continuously\nfor >= 60 min?"}
    D_60 -->|No| IDLE@{ shape: delay, label: "Idle / Tank Full\nInlet = OFF, Flush = OFF" }
    IDLE --> E3

    D_60 -->|Yes| D_10{"Standby Flush\nElapsed >= 10s?"}
    D_10 -->|No| DO_SB@{ shape: delay, label: "10s Standby Flush\nInlet = ON, Flush = ON" }
    D_10 -->|Yes| RST_SB["Reset 60-min Timer\nInlet = OFF, Flush = OFF"]

    DO_SB --> E3
    RST_SB --> E3
```

### 4.4 Valve Output Driver & 2-Second Hydraulic Pulse

```mermaid
flowchart TD
    S4(["Enter Valve Driver"]) --> D_IN{"Inlet Request = ON?"}
    D_IN -->|Yes| D8_ON[/"Set D8 (Inlet + Pump) = ON"/]
    D_IN -->|No| D8_OFF[/"Set D8 (Inlet + Pump) = OFF"/]

    D8_ON --> D_FL{"Flush Request = ON?"}
    D8_OFF --> D_FL

    D_FL -->|No| RST_2S["Reset 2s Delay Timer"]
    RST_2S --> D9_OFF[/"Set D9 (Flush Valve) = OFF"/]

    D_FL -->|Yes| D_2S{"Flush Request ON\nfor >= 2 seconds?"}
    D_2S -->|No| HOLD_D9@{ shape: delay, label: "2s Pressure-Build Delay\nKeep D9 = OFF" }
    D_2S -->|Yes| D9_ON[/"Set D9 (Flush Valve) = ON\n(Hydraulic Pulse / Flush)"/]

    D9_OFF --> D_WDT{"D8 OR D9 ON\nfor >= 60 min?"}
    HOLD_D9 --> D_WDT
    D9_ON --> D_WDT

    D_WDT -->|Yes| WDT["Trigger Anti-Hang (Преброс)\nReset Fill & Post-Fill Latches"]
    D_WDT -->|No| E4(["Return"])
    WDT --> E4
```

### 4.5 TDS Measurement & Water Quality Alarms

```mermaid
flowchart TD
    S5(["Enter TDS Monitor"]) --> D_5M{"Inlet ON Continuously\nfor >= 5 min?"}
    D_5M -->|No| SUPP@{ shape: delay, label: "5-Min Warmup Wait\nSuppress TDS Display & Alarms" }
    SUPP --> E5(["Return"])

    D_5M -->|Yes| READ_A0[/"Read Analog A0 (TDS Probe)"/]
    READ_A0 --> FILT["RC Filter 1 (1s, K=10) -> Multiply x2\n-> 11-Stage Piecewise Scale -> RC Filter 2"]
    FILT --> D_100{"TDS >= 100 ppm?"}

    D_100 -->|Yes| E11@{ shape: display, label: "Error 11 (Membrane Rupture)\nLCD: TDS:!: | Buzzer: 1s / 10s" }
    D_100 -->|No| D_60{"TDS >= 60 ppm?"}

    D_60 -->|Yes| E60@{ shape: display, label: "Error 60 (High TDS Warning)\nLCD: TDS:!: | Buzzer: 20ms / 5s" }
    D_60 -->|No| TDS_OK@{ shape: display, label: "LCD: TDS: N (Normal)" }

    E11 --> E5
    E60 --> E5
    TDS_OK --> E5
```

### 4.6 Runtime Counters, Timeout (`Error 18`), Cycling (`Error 10`) & EEPROM

```mermaid
flowchart TD
    S6(["Enter Counters & EEPROM"]) --> D_RUN{"Inlet Signal (D8) = ON?"}

    %% Running branch
    D_RUN -->|Yes| D_1M{"1-Min Pulse?"}
    D_1M -->|Yes| INC_M["Fill Minutes += 1"]
    D_1M -->|No| D_180
    INC_M --> D_180{"Fill Minutes >= 180?"}
    D_180 -->|Yes| SET_18["Set Error 18 (Timeout)"]
    D_180 -->|No| D_4S
    SET_18 --> D_4S

    D_4S{"New Start (>= 4s ON)?"}
    D_4S -->|Yes| INC_C["Short-Cycle Count += 1"]
    D_4S -->|No| D_6C
    INC_C --> D_6C{"Count > 6 in 10 min?"}
    D_6C -->|Yes| SET_10["Set Error 10 (Cycling)"]
    D_6C -->|No| E6(["Return"])
    SET_10 --> E6

    %% Stopped branch
    D_RUN -->|No| D_5S{"Stopped for 5s?"}
    D_5S -->|Yes| WR_MIN[("Save Total Minutes to EEPROM\nHours = Minutes / 60")]
    D_5S -->|No| D_15S
    WR_MIN --> D_15S

    D_15S{"Tank Full for 15s?"}
    D_15S -->|Yes| WR_CYC[("Increment Total Cycles\nin EEPROM")]
    D_15S -->|No| D_40S
    WR_CYC --> D_40S

    D_40S{"Stopped for 40s?"}
    D_40S -->|Yes| RST_M["Reset Fill Minutes = 0"]
    D_40S -->|No| E6
    RST_M --> E6
```

---

## 5. Typical Fill & Flush Cycle Timing (Sequence Diagram)

This sequence diagram illustrates how the pressure switch, controller, inlet valve/pump (`D8`), and flush valve (`D9`) interact over time during a normal fill cycle — including the 2-second hydraulic pulse delay.

```mermaid
sequenceDiagram
    participant HPS as Tank Switch (HPS)
    participant MCU as Nautilus Controller
    participant D8 as Inlet + Pump (D8)
    participant D9 as Flush Valve (D9)

    HPS->>MCU: HPS = 1 (Tank needs water)
    Note over MCU: Wait 1 min (Anti-chatter debounce)

    MCU->>D8: ON (Start Pre-Fill Flush)
    Note over MCU: 2s delay to build pressure (water hammer)
    MCU->>D9: ON (Open Drain for 10s)
    Note over D8,D9: 10s Membrane Flush
    MCU->>D9: OFF (Begin Normal RO Filtration)

    Note over D8: Filling... (Every 10 min: repeat 2s + 10s flush)
    Note over MCU: After 5 min: Enable TDS Monitoring

    HPS->>MCU: HPS = 0 (Tank FULL)
    Note over MCU: Start 40s Post-Fill Flush
    MCU->>D9: ON (after 2s delay)
    Note over D8,D9: 40s Membrane Rinse
    MCU->>D8: OFF
    MCU->>D9: OFF

    Note over MCU: After 5s: Save Minutes to EEPROM
    Note over MCU: After 15s: Save Cycle Count to EEPROM

    Note over MCU: Wait 60 min Idle (HPS = 0)
    MCU->>D8: ON (Standby Flush)
    MCU->>D9: ON (after 2s delay)
    Note over D8,D9: 10s Standby Rinse
    MCU->>D8: OFF
    MCU->>D9: OFF
```

---

## 6. Timing Parameters: FLProg v0.3 vs. Manual NAU-1.2

The manual (`NAU-1.2.docx`) describes a slightly newer tuned revision compared to the `Nautilus-0,3` FLProg source:

| Parameter | FLProg v0.3 (Actual Code) | Manual NAU-1.2 | Notes |
| :--- | :---: | :---: | :--- |
| Fill start anti-chatter debounce | **1 min** (`B26`) | **1 min** | Exact match |
| Pre-fill flush duration | **10 s** *(via `B28`/`B27`)* | **20 s** | Triggered immediately when `B26` starts |
| Periodic in-fill flush interval | **10 min** (`B28` OFF time) | **11 min** | Repeats while filling |
| Periodic in-fill flush duration | **10 s** (`B27` TOF) | **10 s** | Exact match |
| Drain delay (water-hammer pulse) | **2 s** (`B17` TON) | **2 s** | Exact match |
| Post-fill flush duration | **40 s** (`B35` TON) | **45 s** | Runs after `HPS` indicates full |
| Standby (idle) flush interval | **60 min** (`B20` TON) | **60 min** | Exact match |
| Standby (idle) flush duration | **10 s** (`B24` TON) | **8 s** | Resets 60-min timer |
| Power-on flush | *(40s if tank full)* | **5 s** | v0.3 has no dedicated 5s boot flush |
| TDS alarm enable delay | **5 min** (`B14` TON) | *(not listed)* | Prevents false TDS alarms on startup |
| Short-cycling window (`Error 10`) | **> 6 starts / 10 min** | **> 6 starts / 20 min** | Counter limit = 6 in both |
| Continuous fill timeout (`Error 18`) | **180 min** (`B20` Net 5) | **180 min** | Exact match |
| Anti-hang watchdog (`Преброс`) | **60 min** (`B37` TON) | *(not listed)* | Resets fill/post-fill latches |

---

## 7. Error Codes, Display Priority & Buzzer Patterns

Errors on the display are routed through a priority cascade (`B67` in Net 0; **1 = highest priority**, blinks 1 s ON / 500 ms OFF). `Error 911` overrides the main status line (`Text1`) directly.

| Display Priority | Code | Condition | Blocks Valves? | Buzzer Pattern (`Зуммер`, D13) | Reset Behavior |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **Override (`Text1`)** | **`Error:911` / `АВАРИЯ`** | Leak detected (`D12` or `A1`) | **Yes** | Rapid 250ms ON / 250ms OFF (+ 50ms warble if `A1` still wet) | **Latched until power cycle** |
| **1** | **`Error60`** | `TDS >= 60` and `< 100` (after 5 min fill) | No | 20 ms beep every 5 s | Auto-clears when TDS < 60 or fill stops |
| **2** | **`Error11`** | `TDS >= 100` (membrane rupture, after 5 min fill) | No | 1 s beep every 10 s | Auto-clears when TDS < 100 or fill stops |
| **3** | **`Error01`** | No mains water (`LPS = 0`) | **Yes** | *(Silent)* | Auto-clears when pressure returns |
| **4** | **`Error18`** | Continuous filling >= 180 min | **Yes** | 500 ms beep every 4 s | *Manual: power cycle. Code: resets after 40s (see Section 8)* |
| **5** | **`Error50`** | Cartridge liter limit reached | No | *(Silent)* | *Unconnected / unimplemented in v0.3* |
| **6** | **`Error02`** | Pre-filter pressure < 1 atm while pumping | No | 100 ms beep every 20 s | Auto-clears when pressure recovers or pump stops |
| **7** | **`Error10`** | > 6 fill starts in 10 min (20 min in manual) | **Yes** | 1 s burst of 50 ms chirps every 3 s | *Manual: power cycle. Code: resets on next 10-min pulse (see Section 8)* |
| **8** | **`system:OK`** | No active errors for >= 1 min & no leak | — | Silent | Normal status |

---

## 8. FLProg Code Audit: Bugs, Quirks & Redundant Elements

Because the FLProg schematic was assembled iteratively by a non-IT specialist, several bugs and dead/redundant blocks exist in `Nautilus-0,3.flp.txt` that should be cleaned up if rewriting the firmware:

### Functional Bugs / Discrepancies vs. Manual
1. **Standby Flush Bypasses Fault & Leak Interlock (Critical Safety Bug):**
   In Net 1, the 60-minute standby flush timer `B20` is OR-ed into the final outputs (`B21 = B10 OR B20`, `B22 = B11 OR B20`) **after** the fault gate (`B45`) and flood latch (`B8`). If a leak (`Error 911`) or no-water fault (`Error 01`) occurs while the tank is full (`HPS = 0`), the controller will still open the inlet and flush valves for 10 seconds every 60 minutes!
   - **Fix:** Gate `B20` with `NOT(Fault)` (and `NOT(Leak)`) before OR-ing into the outputs.
2. **`Error 18` (Timeout) Self-Resets After 40 Seconds:**
   In Net 5, when the 180-minute counter `B20` hits its limit (`Таймаут = 1`), `B45` shuts OFF `Сигнал на входной клапан` (`B10`). That triggers `B9` (`TON 40s` on `~B18`), which pulses `B11` and **resets the counter `B20` to 0**, clearing `Таймаут` after 40 seconds instead of latching until power-off as stated in the manual.
   - **Fix:** Latch `Таймаут` in an RS-latch (reset only on boot), or block counter reset when `Таймаут = 1`.
3. **`Error 10` (Short-Cycling) Self-Resets on Next 10-Minute Window:**
   In Net 4, `B10` periodically resets the cycle counter `B20` every 10 minutes even after `>L` has triggered, so `Нарушение цикличности` does not stay latched until power-off.
   - **Fix:** Latch `Нарушение цикличности` in an RS-latch (reset only on boot).
4. **EEPROM Cycle Counter Preset Bug (`B19` in Net 4):**
   `B19` has `SP = CONST(True)` and `P = CONST(1)`, holding its output constant at `1` (which happens to work as a `+1` increment to `B3 = 1 + Счетчик циклов` whenever saved, making the counter block itself redundant).

### Dead / Redundant Elements (Safe to Remove)
- **Abandoned Flowmeter / Cartridge Liter Resource Feature:** Inputs `Кнопка +` (A3), `Кнопка -` (A2); globals `Установка ресурса моулей`, `Sbros litrov`, `Pozicija`, `Данные из ресурса модулей`, `Запись в еепром zadanie`, `Litre resurs`, `Расход воды`, `zapis resurs eeprom`, `Показание флоуметра(РАСХОД)`, `Установка ресурса(экран)`, `ostatok`, `обнулени`, `Дисплей(замена модулей)`; and `Error50` input on `B74` (Net 0).
- **Abandoned Water Temperature Feature:** Globals `Температура воды`, `горячая вода` (always `False`, wired to `B45` in Net 1).
- **Unused / Redundant Logic Blocks:**
  - Net 1: `B25` (`TRUE AND HPS`), `B43` (`TRUE AND Leak`), `B34` (`~HPS AND ~HPS`), `B10`/`B11` checking `~Затопление` a second time (already inside `B45`), and `B15`/`B16` (`Дисплей текст ТДС(управление)`, never read).
  - Net 2: Duplicate leak buzzer path (`B23`/`B24` on `сенсор утечки` in addition to `B8`/`B14` on `утечка OR сенсор утечки`).
  - Net 3: Final comparator `B34` + switch `B35` where both `0` and `1` inputs connect to `B36.Q`.
  - Net 4: Unconnected EEPROM blocks `B0`/`B1` (`Запись количества циклов`).
  - Net 5: Completely unconnected `B3`, `B8`, `B19` (`HPS OR ~HPS`).
  - `Nautilus-0,3_1575280986` / `_simplify`: Duplicate parallel HD44780 display network (Net 5, marked `isNotCompile=True`).
