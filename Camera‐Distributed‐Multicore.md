# Level 03 - Distributed Multicore Vision System

## 📌 Project Overview
This project demonstrates advanced **Asynchronous Multiprocessing** on the Sony Spresense platform. By distributing the camera driver, timing logic, and pixel analysis across three separate ARM Cortex-M4F cores, we achieve a high-performance vision pipeline utilizing **Zero-Copy** memory management.



---

## 🏗️ System Architecture
The solution is partitioned into three specialized functional modules to ensure non-blocking performance:

### 1. Main Core (Core 0): The I/O Server
* **Role:** Hardware Abstraction Layer (HAL).
* **Responsibility:** Manages the physical Sony Camera and SD Card (SDHCI) drivers.
* **Logic:** Acts as a central hub and message router, forwarding raw image pointers from hardware to the Analyst core.

### 2. SubCore 2: The Orchestrator
* **Role:** System State Management and Timing.
* **Responsibility:** Manages the 5-second capture interval and generates unique file naming conventions (e.g., `IMG_001.JPG`).
* **Logic:** Listens for Serial commands (Start/Pause) and issues capture requests to the Main Core.

### 3. SubCore 3: The Analyst
* **Role:** Computational Worker.
* **Responsibility:** Performs pixel-level brightness analysis.
* **Feedback:** Provides a physical "Heartbeat" via **LED3** during active processing.
* **Efficiency:** Employs a stepped sampling algorithm to minimize CPU overhead.



---

## 📡 Inter-Processor Communication (IPC)
Communication is handled via the Spresense MP library using a shared header `vision_ipc.h`. Data is passed by **reference (pointers)** rather than **value (copying)** to maximize speed and minimize RAM fragmentation.

| Signal | Origin | Destination | Description |
| :--- | :--- | :--- | :--- |
| `CMD_CAM_READY` | Main | Sub2 | Notifies that hardware is ready; starts loop. |
| `CMD_STOP_LOOP` | Main | Sub2 | Pauses the capture timer. |
| `CMD_REQ_CAPTURE` | Sub2 | Main | Requests a new image frame from hardware. |
| `CMD_PROCESS_IMG` | Main | Sub3 | Hands off a memory address for analysis. |
| `CMD_SAVE_FILE` | Sub3 | Main | Analysis complete; requests SD persistence. |
| `CMD_SHUTDOWN` | Main | All | Synchronized hardware shutdown and SD unmount. |

---

## 🚀 Deployment Guide

### 1. Installation Sequence
To ensure the Main Core can successfully synchronize with the SubCores, flash the binaries in the following order:
1.  **Flash SubCore 3** (The Analyst)
2.  **Flash SubCore 2** (The Orchestrator)
3.  **Flash Main Core** (The I/O Server)

### 2. Operation
Open the Arduino Serial Monitor (set to **115200 baud**) and use the following hotkeys:
* **`1`**: Start the automatic 5-second capture loop.
* **`0`**: Pause the loop (Camera hardware remains active).
* **`q`**: Safe Shutdown (Flushes buffers, unmounts SD card, and halts system).

---

## 🛠️ Key Technical Concepts
* **Zero-Copy Memory:** The image buffer remains stationary in shared RAM. Only the 32-bit memory address is passed between cores, eliminating the latency of moving large data sets.
* **Asynchronous Polling:** Each core utilizes `MP.Recv` with specific `subid` filters to check mailboxes without blocking the execution of other logic.
* **Hardware Heartbeat:** Dedicated GPIO (LED3) control from SubCore 3 provides real-time telemetry, proving the processing core is active even during heavy I/O on the Main Core.

---

## 📜 License
This project is released under the **MIT License**.

> Copyright (c) 2026 [Your Name]
> 
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files... (See full license text in repository).

---