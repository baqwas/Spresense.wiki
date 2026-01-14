# 🔌 Common Sensors & Wiring Guide

To build a project, you must first determine if your sensor is 1.8V Native or requires the Extension Board's Level Shifters. 

This table is a vital reference for your viewers to keep open while they are breadboarding. It distinguishes between the "raw" 1.8V logic of the Main Board and the "protected" 3.3V/5V logic of the Extension Board.

## 📊 Sensor Compatibility Matrix

Sensor Type | Popular Model | Connection Point | Logic Level | Notes
-- | -- | -- | -- | --
Standard Digital | HC-SR04 (Ultrasonic) | Extension Board | 5V | Set jumper to 5V.
Environmental | BME280 / BMP280 | Extension Board | 3.3V | Most breakout boards (Adafruit/Sparkfun) are 3.3V.
Display | I2C OLED (SSD1306) | Extension Board | 3.3V | Ensure I2C pull-up resistors match the jumper setting.
Motion | MPU-6050 (IMU) | Extension Board | 3.3V | Use the I2C pins on the Extension Board.
Camera | Spresence Camera | Main Board (Dedicated) | 1.8V | Uses the specific flat flex cable (FFC) connector.
Microphone | Electret / Analog Mic | Extension Board | Analog | Connect to the white 3-pin or 4-pin analog headers.
GPS Antenna | Passive/Active Antenna | Main Board | RF | Uses the tiny U.FL connector on the Main Board.

## 🛠️ When to use the Main Board (1.8V) vs. Extension Board 

### 🟢 Use the Main Board Headers if: 

* You are building a compact, wearable, or drone-mounted device where weight is critical. 
* You are using specialized 1.8V sensors (often found in mobile phone parts). 
* You are an advanced user comfortable with using external Level Shifters (like the TXB0108). 

### 🔵 Use the Extension Board if: 

* You are a beginner or hobbyist using "standard" Arduino sensors. 
* You need an SD Card slot for data logging. 
* You need an Audio Jack for headphones or speakers. 
* You want to use the standard Arduino Shield form factor. 

### ⚠️ The "Safe" Wiring Workflow 

The specific order of operations is: 

* Identify Sensor Voltage: Check the datasheet of your sensor. If it says "3.3V to 5V," it cannot go on the Main Board. 
* Set the Jumper: Move the physical jumper on the Extension Board to match the sensor (usually 3.3V). 
* Power Down: Always wire sensors while the USB is unplugged. 
* Double Check Grounds: Ensure the ground (GND) of your sensor is connected to the GND of the Spresence. 

[!NOTE] 💡 Pro Tip for Viewers 

_If you are unsure, always use the Extension Board. It is much safer to accidentally send a 1.8V signal into a 3.3V-configured pin than it is to send a 3.3V signal into a 1.8V-only pin._ 

