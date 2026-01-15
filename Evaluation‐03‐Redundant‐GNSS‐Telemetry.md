# 🛰️ GNSS Redundant Telemetry System 
## Executive Summary 

This project establishes a high-reliability GNSS (Global Navigation Satellite System) data bridge using the Sony Spresense. It features a "Redundant Data Path" architecture designed to prevent data loss during connectivity interruptions: 
* **Live Path**: Real-time JSON telemetry via USB to an Ubuntu Gateway and Node-RED Dashboard. 
* **Archive Path**: Local "Blackbox" logging to an onboard 32GB microSD card in CSV format. 

## Hardware Manifest 

Component | Specification
-- | --
Processor | Sony Spresense Main Board (CXD5602)
Interface | Sony Spresense Extension Board
Antenna | Active GNSS Antenna (U.FL connector)
Storage | 32GB MicroSDHC (Formatted FAT32)
Connectivity | 15ft High-Shielding USB Cable
Host System | Ubuntu 24.04 LTS

## Firmware (Arduino) 

The firmware handles three concurrent tasks: high-precision GNSS acquisition, Atomic Clock synchronization, and responding to Serial interrupts for remote data retrieval. 
### Key Features 

* **Atomic Sync**: Extracts UTC time directly from satellite atomic clocks for ISO-8601 timestamps. 
* **Non-Blocking Logging**: Simultaneous Serial (JSON) and SD (CSV) output. 
* **Status Indicators**: 
  * **LED0** (System Ready): Solid when GNSS engine is initialized. 
  * **LED3** (Disk Activity): Flashes during physical SD write operations. 

## Software Stack (Ubuntu) 
### Python Gateway Service

A background daemon (`gateway.py`) that monitors the serial port, validates JSON packets, and bridges the data to an MQTT broker.

* Service Manager: Managed via systemd.
* Path: `/etc/systemd/system/spresense-gateway.service`

### Remote Retrieval Tool (`fetch_logs.py`) 

A specialized utility to extract recorded data without physically removing the SD card. It sends a trigger character (`R`) to the Spresense to initiate a high-speed data dump. 

```
# To retrieve logs:
sudo systemctl stop spresense-gateway.service
python3 fetch_logs.py
sudo systemctl start spresense-gateway.service
```

### Data Schema
#### Real-Time (JSON) 
Used for live telemetry and dash boarding.

```json
{
  "UTC": "2026-01-14T22:45:01Z",
  "Signal": {"satellites": 12},
  "Location": {"lat": 35.123456, "lon": 139.123456}
}
```

#### Archive (CSV) 
Optimized for long-term analysis in Excel or GIS software.

 | Timestamp_UTC | Satellites | Latitude | Longitude | 
 | :--- | :--- | :--- | :--- | 
 | 2026-01-14T22:45:01Z | 12 | 35.123456 | 139.123456 | 

## Visualization (Node-RED) 

The UI provides critical telemetry feedback at a glance: 
* **Needle Gauge**: Displays current satellite visibility with defined safety sectors.
* **Peak Signal**: A persistent memory-based display tracking the maximum satellite count and time of occurrence. 
* **Heartbeat Monitor**: Visual indicator of incoming data frequency. 

## Troubleshooting 
* **SD Init Fail**: If LED3 flashes rapidly on boot, the SD card is either missing or not formatted to FAT32. 
* **Port Busy**: Ensure the systemd service is stopped before using the fetch_logs.py script. 
* **Voltage Drop**: If the board resets during SD writes, check the 15ft cable integrity or use a powered hub. 

