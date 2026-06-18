CAN-Based Automotive Dashboard

📌 Overview

This project implements a CAN-based automotive dashboard using a PIC microcontroller. It simulates vehicle parameters like speed, gear position, and temperature and transmits them over the CAN bus between ECUs.


⚙️ Features
* CAN communication using message IDs
* Speed calculation using ADC
* Gear control via keypad
* Temperature monitoring


🔌 Hardware
* PIC Microcontroller (PIC18 series)
* CAN Transceiver (MCP2551)
* CLCD Display (16x2)
* Digital Keypad
* Potentiometer (for simulation)


💻 Software
* MPLAB X IDE
* XC8 Compiler
* Embedded C

  
▶️ How to Run
1. Open project in MPLAB X
2. Build using XC8 compiler
3. Flash `.hex` using PICkit
4. Connect hardware and power ON


📡 CAN Message IDs
* Speed → 0x01
* Gear → 0x02
* Temperature → 0x03


🚀 Future Scope
* Add receiver ECU
* Improve CAN error handling
* Integrate advanced display

Author
Mrunal Halgekar

