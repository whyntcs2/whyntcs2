# Hi, I'm Trần Nguyễn Nhật Tân

**Embedded Firmware Developer | Seeking an Embedded Software Internship**

Fourth-year Computer Electronics student at PTIT (expected graduation: 2028).
I write firmware in C for ARM Cortex-M microcontrollers, from register-level
drivers to FreeRTOS applications.

* 📍 Location: Hanoi, Vietnam
* 🎓 Education: Posts and Telecommunications Institute of Technology (PTIT)
* 💼 Focus: Embedded C, Cortex-M3/M4, RTOS, Peripheral Drivers & Embedded Linux
* 📫 Contact: [nhattan01052005@gmail.com](mailto:nhattan01052005@gmail.com) | Phone: 0942152005

---

## 🛠️ Tech Stack & Core Competencies

* **Languages:** Embedded C, Assembly, Verilog HDL
* **Hardware & Architectures:** ARM Cortex-M3/M4, ESP32
* **Firmware Development:** Bare-metal register-level drivers, STM32 SPL, FreeRTOS
* **Protocols & Interfaces:** UART, SPI, I2C, DMA, ADC, PWM, MQTT, ESP-NOW
* **Tools & Environments:** Keil µVision 5, PlatformIO, VS Code, ModelSim, Quartus Prime, Logic Analyzer, Git, Altium Designer, GNU Arm Toolchain, Makefile

---

## 🚀 Featured Projects
### [STM32 Fingerprint Door Lock](https://github.com/whyntcs2/BTL_HTNN1)
`C` `STM32F103` `FreeRTOS` `STM32 SPL` `ESP32-C3` `UART` `I2C` `PWM`

Access control system with fingerprint and PIN unlocking, an on-device admin
menu, Google Sheets logging, and Wi-Fi firmware updates for the STM32.
The STM32 firmware runs 8 FreeRTOS tasks.

**My contribution (team project):**
- Wrote the AS608 fingerprint driver from scratch over UART: packet framing,
  checksum validation, timeouts, enrollment, search and deletion
- Built the AS608 task with command/event queues, duplicate-finger detection,
  cancellable enrollment and automatic recovery after communication errors
- Designed the Control task as an 11-state machine coordinating the sensor,
  keypad, servo, buzzer, OLED and ESP32 link
- Implemented PIN fallback after 3 failed scans and a 5-minute lockout
  stored in flash, so it survives a power cycle
