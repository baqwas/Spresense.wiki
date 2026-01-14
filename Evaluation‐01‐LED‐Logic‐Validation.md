# Evaluation 01: LED Logic Validation (Safe Mode)

## 📋 Project Overview
This project validates the physical logic of the Sony Spresence Main Board. It uses the universal `digitalWrite()` method to ensure compatibility across different Linux environments (specifically Ubuntu) where native Sony driver paths may vary.

---

## 🔬 Technical Specifications
* **Target Hardware:** Sony Spresence Main Board (CXD5602)
* **Onboard Indicators:** 4x Blue/Green LEDs (D1, D2, D3, D4)
* **Baud Rate:** 115200
* **Memory Config:** 768 KB (MainCore)

## ⚙️ Computational Workflow
1. **Setup:** Initializes the serial buffer and sets the direction of pins `LED0` through `LED3` to `OUTPUT`.
2. **Execution:** Performs a sequential "sweep" (Low-to-High then High-to-Low) to verify that the GPIO expander is responsive.
3. **Rest:** A 1-second delay is added between pulses to allow for manual visual verification.

## 🛠️ Prerequisites
- Sony Spresence Board Package installed via Arduino IDE 2.3+.
- User added to the `dialout` group: `sudo usermod -a -G dialout $USER`.
- Board connected to the **Main** micro-USB port. 

---

### 🔍 Developer's Note: The `<led.h>` vs. `digitalWrite()` Pivot
During the development of this evaluation, initial attempts were made to utilize the native Sony Spresence `<led.h>` library. However, due to specific linker challenges within the Ubuntu/Linux environment—where the compiler failed to resolve references to `led_initialize()`—the decision was made to pivot to the universal Arduino `digitalWrite()` method. 

**Why this matters:**
- **Portability:** This version works regardless of specific SDK path configurations or OS-specific linker behaviors.
- **Reliability:** It uses the stable ``Arduino.h`` core, ensuring that beginners can achieve a "_First Light_" success without fighting environment variables.
- **Transparency:** We prioritize a functional "_Heartbeat_" over proprietary driver implementation for initial hardware validation. 
