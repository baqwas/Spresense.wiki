# Multicore SD I/O Architecture (Main + SubCore 2)

This page documents the implementation of a decentralized I/O system where the Main Core acts as a hardware server for SubCores that lack physical access to the SDHCI controller.

## 🏗️ Hardware Topology
On the Sony Spresense (CXD5602), peripheral access is restricted to avoid resource contention. Only the **Main Core** can initialize and write to the SD Card via the Extension Board.



## 📋 Implementation Steps

### 1. Interface Contract (commands.h)
Both cores must share a common header to ensure memory alignment for IPC (Inter-Processor Communication).
- **Location:** `src/level-02-core/04_sd_multicore/commands.h`

### 2. SubCore 2: The Requester
SubCore 2 handles background tasks and sends pointer-based messages to the Main Core when data needs to be saved.
- **Key Function:** `MP.Send(msgid, (void*)&msg, 0);`
- **Constraint:** SubCores use `MP.begin()` without arguments.

### 3. Main Core: The I/O Server
The Main Core initializes the `SDHCI` hardware and listens for requests from SubCore 2.
- **Key Function:** `MP.begin(2);` (Wakes SubCore 2)
- **Key Function:** `MP.Recv(&msgid, (void*)&msg, 2);` (Listens to SubCore 2)

## 🚦 Flashing Sequence
To ensure system stability, follow this sequence:
1. **Flash SubCore 2** (Tools > Core > SubCore 2).
2. **Flash Main Core** (Tools > Core > MainCore).
3. **Reset Hardware** and monitor Serial at 115200 baud.

## ⚖️ License
This implementation is released under the **MIT License**.