# Intralogistics Warehouse Simulation (TIA Portal + HMI + Factory I/O)
This repository contains a **TIA Portal** + **Factory I/O** project that simulates a small intralogistics warehouse with conveyors, storage (Lager), and two 3-axis robot arms (X/Y/Z). The project includes PLC logic, an HMI.

![Automation_1](https://github.com/user-attachments/assets/22cfa839-d0ad-451c-a628-39b5740f62d4)
![Automation_3](https://github.com/user-attachments/assets/9b63da44-30dd-4a20-b9ed-c8a443561a41)
![Automation_2](https://github.com/user-attachments/assets/69dd3c7e-f4b9-46d3-a8fb-3c19b00b151c)
![Automation_4](https://github.com/user-attachments/assets/c05e8284-7842-475f-947d-5ea9a87276d0)


## Features
- **Material flow:** Multiple conveyor bands with sensors (PE/PS), diverters, and buffer zones.
- **Storage (Lager):** Rack locations with simple WMS-like addressing and occupancy tracking.
- **Two robot arms:** Cartesian (X/Y/Z) pick-and-place with interlocks, soft limits, and homing.
- **HMI:** Start/Stop, manual/jog, alarms, mode selection (Auto/Manual), counters, and status overview.
- **Sequencing:** Order generation, pallet detection, pick/place cycles, error recovery routines.

## System Architecture
- **PLC:** Siemens (TIA Portal). Suggested: S7‑1200/1500. Program organized in OB/FB/FC with UDTs.
- **Simulation:** Factory I/O scene with IO points mapped to PLC via OPC/PLC driver.
- **HMI:** WinCC (within TIA Portal) with faceplates for conveyors and robots.
- 
## Requirements
- **Siemens TIA Portal** (specify your exact version when committing, e.g. v15/v16).
- **WinCC** matching your TIA version.
- **Factory I/O** (latest) with the Siemens driver (S7‑1200/1500 or OPC UA).
- Optional: **PLC hardware** (S7‑1200/1500) or **PLCSIM/PLCSIM Advanced**.

## Getting Started
1. **Clone** this repo and open the TIA Portal project (`/TIA/`) and Factory I/O scene (`/FactoryIO/`).
2. In **Factory I/O**, load the scene and set the **Driver** to your PLC/PLCSIM, verify IP/slot.
3. In **TIA**, open the project, compile, and **download** to PLC/PLCSIM.
4. Start **WinCC Runtime** (or transfer to panel).
5. Press **Start** on the HMI (Auto mode) and observe material flow.


## License
Copyright (c) 2025 Safir Kebieh
