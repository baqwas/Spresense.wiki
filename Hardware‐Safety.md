# ⚠️ Hardware Safety &amp; Voltage Guide 

The Sony Spresence is a high-performance professional board. Unlike many hobbyist boards, it operates on **1.8V CMOS** logic. Before you plug in your first jumper wire, please read this guide to ensure you don't accidentally "_magic smoke_" your hardware. 
## ⚡ The Golden Rule: 1.8V vs. 3.3V/5V 

Component | Logic Voltage | Warning 
---|---|--- 
Main Board Pins | 1.8V Only | NEVER connect 3.3V or 5V signals directly to these pins. 
Extension Board Pins | 3.3V or 5V | Configurable via a physical jumper on the board. 

### 🛑 Common Beginner Mistake 

Connecting a standard HC-SR04 Ultrasonic sensor (5V) or a basic DHT11 (3.3V/5V) directly to the Main Board headers will likely destroy the GPIO pins on the Sony chip. 

## 🛠️ Using the Extension Board Safely 

The Extension Board is your "_shield_" against high voltages. It includes level shifters to bridge the gap between the Spresence and the outside world. 

### The Voltage Jumper 

Locate the physical jumper pins on the Extension Board (near the edge). 

* **3.3V Position**: Set here for most modern sensors (BMP280, OLED displays, etc.). 

* **5V Position**: Set here for legacy sensors or specific 5V modules. 

### Powering the Board 

* **Micro-USB** (Main Board): Used for data, debugging, and powering the board while coding. 
* **Micro-USB** (Extension Board): Provides extra current for power-hungry applications (like driving speakers or multiple sensors). 
* **Battery**: You can connect a battery to the BATT pins, but ensure it is within the rated range (see manual). 

## 🎤 Audio & Camera Safety 

* **Microphones**: Only use Electret Condenser Microphones or the specific Spresence Microphone Add-on board. Do not feed line-level audio (like from a phone) directly into the mic pins without attenuation. 
* **Camera Ribbon Cable**: The camera connector is extremely fragile. Always power off the board before inserting or removing the camera ribbon cable. Static electricity or a crooked insertion can short the camera bus. 

## 📝 Checklist Before Powering On 

1. [ ] Is the Main Board firmly seated on the Extension Board? 
2. [ ] If using the Extension Board, is the jumper set to the correct voltage (3.3V or 5V)? 
3. [ ] Are there any loose wires touching the metal shielding on the Main Board? 
4. [ ] Are you using a high-quality Micro-USB cable? (Cheap cables often cause "_Board not found_" errors due to voltage drops). 

## 🆘 "I think I fried it..."

If your board is getting extremely hot near the CXD5602 chip (the large silver square) or the PC no longer recognizes the USB device after you connected a sensor, the over-voltage protection may have failed. 

* **Unplug immediately**. 
* **Check your wiring** against the [Official Sony Pinout Diagram](https://www.google.com/search?q=https://developer.sony.com/develop/spresence/developer-tools/hardware-documentation). 
