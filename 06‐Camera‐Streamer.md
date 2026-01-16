# Level 02: Continuous Camera Streamer

This implementation demonstrates the **Asynchronous Streaming Architecture** of the Sony Spresense. Unlike the single-shot capture method, this level utilizes the hardware's internal Image Signal Processor (ISP) to push continuous frames into a memory buffer.

## 🏗️ Architectural Overview
The Spresense camera module uses a high-speed parallel interface. To prevent the CPU from being "locked" during image acquisition, we use a **Frame Callback System**.

- **Non-Blocking Logic**: The `loop()` function remains free to handle user input while the camera driver runs in the background.
- **Hardware Callback**: Every time the sensor finishes a frame scan, the hardware triggers `CamCB()`, which increments our counters and validates data integrity.

## 📋 Processing Workflow
1. **Initialization**: The Main Core establishes communication with the Camera ISP and validates the driver state. 
2. **Configuration**: The sensor is set to **QVGA resolution (320x240)** in JPG format to optimize memory throughput for high-frequency streaming. 
3. **Streaming**: Upon activation, the hardware pushes frames to a shared memory buffer, triggering the `CamCB` callback for every valid frame. 
4. **Metrics**: The system calculates the **Estimated FPS** by measuring the temporal delta between 5-second reporting windows. 

## ⌨️ User Interface & Control
The system features a Serial-based command interface to manage hardware resources:

| Command | Action | System Response |
| :--- | :--- | :--- |
| `1` | **START** | Resets counters, opens the hardware stream, and starts the FPS timer. |
| `0` | **STOP** | Halts the hardware engine and releases the ISP memory locks. |

## 📊 Performance Metrics
The Serial Monitor provides a status report every 5 seconds:
`📊 STREAM STATS: Total Frames: 151 | Seconds: 5.00 | Est. FPS: 30.20`

## ⚖️ License
Released under the **MIT License**. 