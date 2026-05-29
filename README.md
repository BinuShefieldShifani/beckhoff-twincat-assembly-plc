# 🏭 Beckhoff TwinCAT — Automated 3-Buffer Assembly System

> Full industrial PLC system for automated multi-part assembly with AGV coordination, colour/shape scanning, partial assembly handling, and HMI visualisation — implemented in **Structured Text (IEC 61131-3)** on **Beckhoff TwinCAT 3**.

![TwinCAT](https://img.shields.io/badge/Beckhoff-TwinCAT_3-blue)
![Language](https://img.shields.io/badge/Language-Structured_Text_(ST)-orange)
![Standard](https://img.shields.io/badge/Standard-IEC_61131--3-green)
![Mode](https://img.shields.io/badge/Modes-Auto_%2F_Manual_%2F_E--Stop-red)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📌 Overview

This project implements a full automated assembly station controlling an **ABB robot arm**, a **scanning station**, three **part buffers**, and an **AGV (Automated Guided Vehicle)** interface. The system handles complete assembly cycles, partial assembly with AGV coordination, colour and shape verification, and both automatic and manual operating modes.

---

## 🏗️ System Description

### Physical Setup

```
┌─────────────────────────────────────────────────────────────┐
│                    ASSEMBLY STATION                         │
│                                                             │
│  [Buffer 1]   [Buffer 2]   [Buffer 3]                       │
│  Plate/Cyl/   Plate/Cyl/   Plate/Cyl/                       │
│  Octagon      Octagon      Octagon                          │
│      │             │            │                           │
│      └─────────────┼────────────┘                           │
│                    │                                        │
│              [ABB Robot]                                    │
│                    │                                        │
│         ┌──────────┼──────────┐                             │
│         │          │          │                             │
│   [Scanner]  [Assembly    [AGV Pick/                        │
│   Station]   Station]     Place Pos]                        │
│                                │                            │
│                           [AGV Interface]                   │
└─────────────────────────────────────────────────────────────┘
```

### Part Types

Each buffer can hold one of three part shapes:
- **Plate**
- **Cylinder**
- **Octagon**

Each part is identified by **colour** and **shape** via the scanning station.

---

## ⚙️ System Operation

### Full Assembly Cycle (Auto Mode)

```
1. Robot picks part from each buffer
         │
         ▼
2. Places part at scanning station
         │
         ▼
3. Scans colour + shape
         │
         ▼
4. Returns part to buffer
         │
         ▼
5. All 3 buffers scanned → check if all same colour
         │
    ┌────┴────┐
   Yes        No
    │          │
    ▼          ▼
6. Request   Wait for
   AGV        correct
              parts
    │
    ▼
7. AGV delivers assembly plate
         │
         ▼
8. Robot picks assembly plate from AGV
         │
         ▼
9. Places plate on assembly station
         │
         ▼
10. Robot picks all 3 buffer parts
    and assembles onto plate
         │
         ▼
11. Robot sends completed assembly
    back to AGV
```

### Partial Assembly Handling

The system handles missing parts via a dedicated partial assembly flow:

```
Missing part detected
         │
         ▼
Assemble available parts onto plate
         │
         ▼
Send PARTIALLY assembled plate to AGV
         │
         ▼
Wait for AGV to return with missing part
         │
         ▼
Pick missing part → place in buffer
         │
         ▼
Receive partially assembled plate back from AGV
         │
         ▼
Pick missing part from buffer
         │
         ▼
Complete assembly on plate
         │
         ▼
Send completed plate to AGV
```

---

## 📁 Project Structure

```
StudentStation/
├── StudentStation.sln                  # Solution file
├── StudentStation/
│   ├── StudentStation.tsproj           # TwinCAT project file
│   ├── POUs/                           # Program Organisation Units
│   │   ├── MAIN.TcPOU                  # Main program — task scheduler
│   │   ├── AutoMode.TcPOU              # Full automatic assembly cycle
│   │   ├── ManualMode.TcPOU            # Manual jog/override mode
│   │   └── HMIUpdates.TcPOU            # HMI variable synchronisation
│   ├── ABBControl/                     # ABB robot motion control POUs
│   │   ├── ABBAssemble.TcPOU           # Assembly sequence control
│   │   ├── ABBGotoAGVPos.TcPOU         # Move robot to AGV position
│   │   ├── ABBGotoBuffer.TcPOU         # Move robot to buffer positions
│   │   ├── ABBGotoHome.TcPOU           # Home position routine
│   │   ├── ABBGotoScanner.TcPOU        # Move to scanning station
│   │   ├── ABBGotoTable.TcPOU          # Move to assembly table
│   │   ├── ABBPickLeaveBuffer.TcPOU    # Pick/place at buffer
│   │   ├── ABBPickLeaveContainerAGV.TcPOU    # Pick/place at AGV
│   │   ├── ABBPickLeaveContaineronTable.TcPOU # Pick/place on table
│   │   ├── ABBPickLeaveScanner.TcPOU   # Pick/place at scanner
│   │   ├── ABBScanContainer.TcPOU      # Scan trigger and read
│   │   └── ABBScannerStation.TcPOU     # Scanner station control
│   ├── Automation Library/             # Core system logic
│   │   ├── MAIN.TcPOU                  # System entry point
│   │   ├── AutomationLibrary.TcPOU     # Shared automation routines
│   │   ├── AGVControlSystem.TcPOU      # AGV request/response handling
│   │   ├── BookingSystem.TcPOU         # Part booking and reservation
│   │   ├── OrderHandling.TcPOU         # Order management logic
│   │   ├── RobotControlSystem.TcPOU    # Robot command dispatcher
│   │   ├── RobotPosTracker.TcPOU       # Robot position state tracking
│   │   ├── SensorReader.TcPOU          # Sensor input processing
│   │   ├── SensorSimulation.TcPOU      # Simulation mode sensors
│   │   └── Visualaisation_Control.TcPOU # HMI/VISU control logic
│   ├── GVLs/                           # Global Variable Lists
│   │   └── GVL.TcGVL                   # System-wide global variables
│   ├── DUTs/                           # Data Unit Types (structs/enums)
│   │   ├── ABBPositions.TcDUT          # Robot position definitions
│   │   ├── ABBXYPOS.TcDUT              # XY coordinate structure
│   │   ├── COLOR.TcDUT                 # Colour enumeration
│   │   ├── OrderPLC.TcDUT              # Order data structure
│   │   ├── PLCRobotOrder.TcDUT         # Robot command structure
│   │   ├── Station.TcDUT               # Station state structure
│   │   ├── Storage.TcDUT               # Buffer storage structure
│   │   ├── Table.TcDUT                 # Assembly table structure
│   │   ├── griper.TcDUT                # Gripper state structure
│   │   ├── part.TcDUT                  # Part data structure
│   │   ├── scanner.TcDUT               # Scanner result structure
│   │   ├── stationOne.TcDUT            # Station instance type
│   │   └── storageOne.TcDUT            # Storage instance type
│   └── VISUs/                          # HMI Visualisations
│       ├── RobotStation.TcVIS          # Robot station overview
│       ├── Station.TcVIS               # Station status display
│       ├── StationControl.TcVIS        # Manual control panel
│       └── Visualization.TcVIS         # Main HMI screen
```

---

## 🎮 Operating Modes

### Auto Mode (`AutoMode.TcPOU`)
Full closed-loop automatic operation:
- Scans all buffer parts on startup
- Requests AGV when assembly conditions are met
- Handles full and partial assembly cycles autonomously
- Returns to idle state after each completed order

### Manual Mode (`ManualMode.TcPOU`)
Operator-controlled mode for:
- Individual robot jog movements
- Manual pick/place operations
- Buffer position overrides
- Testing and commissioning

### Emergency Stop
- Hardware E-Stop monitored at all times
- Safe state: robot halted, all outputs de-energised
- Manual reset required before resuming Auto mode

---

## 🤖 AGV Interface

The system communicates with the AGV via the `AGVControlSystem.TcPOU` using a request/response handshake:

| Signal | Direction | Description |
|---|---|---|
| AGV Request | PLC → AGV | Request AGV to dock at station |
| AGV Arrived | AGV → PLC | Confirms AGV is in position |
| Assembly Plate Ready | PLC → AGV | Signals AGV to collect plate |
| Partial Assembly Flag | PLC → AGV | Indicates partial assembly sent |
| Missing Part Present | AGV → PLC | AGV has returned with missing part |

---

## 🔬 Scanning Station

The scanner identifies each part by:
- **Shape** — Plate / Cylinder / Octagon
- **Colour** — used to match parts for assembly

Results are stored in the `scanner.TcDUT` structure and used by `OrderHandling.TcPOU` to determine assembly eligibility.

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| PLC Platform | Beckhoff TwinCAT 3 |
| Programming Language | Structured Text (ST) — IEC 61131-3 |
| Robot | ABB (controlled via TwinCAT ADS) |
| HMI | TwinCAT VISU (4 screens) |
| AGV Communication | Digital I/O handshake |
| Scanner | Colour + shape sensor via digital/analog I/O |

---

## 🚀 Opening the Project

1. Install **Beckhoff TwinCAT 3** (XAE — Engineering environment)
2. Open `StudentStation.sln` in TwinCAT XAE
3. Review `GVLs/GVL.TcGVL` for I/O mapping — update to match your hardware
4. Adjust robot positions in `ABBPositions.TcDUT` for your physical setup
5. Activate configuration and download to target

> **Note:** This project was developed and tested on a specific physical station. I/O addresses, robot positions, and sensor calibration values will need to be adapted for different hardware setups.

---

## 👤 Author

**Binu Shefield Shifani**
Software Engineer (5 years, Cognizant Technology Solutions)
MS AI & Automation · University West, Trollhättan, Sweden

[![GitHub](https://img.shields.io/badge/GitHub-BinuShefieldShifani-black?logo=github)](https://github.com/BinuShefieldShifani)

---

## 📄 License

MIT License — free to use for educational and research purposes.
