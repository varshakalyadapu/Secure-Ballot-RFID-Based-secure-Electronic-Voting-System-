# 🗳️ SecureBallot: RFID-Based Secure Electronic Voting System

<div align="center">

### An Embedded Voting System Prototype Engineered with ARM7 LPC2148 and Embedded C

<br>

<img src="https://img.shields.io/badge/PROJECT-SECURE%20BALLOT-007BFF?style=for-the-badge&labelColor=555555" />

<img src="https://img.shields.io/badge/PLATFORM-LPC2148%20ARM7-0099CC?style=for-the-badge&labelColor=555555" />

<img src="https://img.shields.io/badge/PROTOCOL-I2C%20%7C%20UART-EF3340?style=for-the-badge&labelColor=555555" />

<img src="https://img.shields.io/badge/LANGUAGE-EMBEDDED%20C-00CC33?style=for-the-badge&labelColor=555555" />

<img src="https://img.shields.io/badge/IDE-KEIL%20µVISION-F47721?style=for-the-badge&labelColor=555555" />

<img src="https://img.shields.io/badge/MEMORY-AT24C256%20EEPROM-8A2BE2?style=for-the-badge&labelColor=555555" />

<img src="https://img.shields.io/badge/STATUS-COMPLETE-00CC33?style=for-the-badge&labelColor=555555" />

</div>

---

## 📌 Project Information

| Details | Information |
| :--- | :--- |
| 🗳️ Project Name | SecureBallot: RFID-Based Secure Electronic Voting System |
| ⚙️ Microcontroller | NXP LPC2148 ARM7TDMI-S |
| 💻 Programming Language | Embedded C |
| 🔗 Communication Protocols | UART and I2C |
| 💾 External Memory | AT24C256 EEPROM |
| 📺 Display | 20x4 LCD |
| ⌨️ Input Device | 4x4 Matrix Keypad |
| 📡 RFID Module | EM-18 |
| 🛠️ IDE | Keil µVision |

---

## 📌 Overview

SecureBallot is a real-time embedded application engineered to secure, automate, and streamline electoral operations.

Built on the NXP LPC2148 ARM7TDMI-S microcontroller, it integrates RFID card authentication, matrix keypad password protection, I²C external EEPROM storage, an RTC clock, and an LCD dashboard interface to manage everything from voter registration to vote tallying and tie detection.

The system enforces separate interfaces for Election Officers (administrative mode) and Voters (polling mode), ensuring one-vote-per-voter enforcement backed by non-volatile storage.

> 💡 **Disclaimer:** SecureBallot is an academic embedded-systems prototype designed to demonstrate multi-peripheral interfacing, state machines, and non-volatile data management. Real elections require independent security assessments, tamper resistance, and formal regulatory compliance.

---

## ✨ Features

### 👮 Officer Interface (Administrative Mode)

- 🔐 **Dual-Factor Authentication:** Verified via Officer RFID card and a 4-digit security password.
- 👥 **Voter Management:** Add new voter records, remove existing voters, or reactivate previously deactivated voters.
- ⏱️ **Election Schedule Control:** Set election start and stop times using the internal RTC.
- 📊 **Result Tallying & Tie Detection:** Computes candidate vote counts and detects ties among leading candidates.
- 🧹 **System Reset:** Clear cast votes and reset voter status flags for a new election cycle.
- 🔑 **Credential Management:** Change administrative officer password stored in persistent EEPROM.

### 🗳️ Voter Interface (Polling Mode)

- 🪪 **RFID Identification:** Voter verification via EM-18 RFID reader on UART.
- 🛑 **Anti-Double Voting Guard:** Checks EEPROM status flags to prevent duplicate votes.
- 🔐 **Password Verification:** 4-digit voter PIN authentication before ballot access.
- 🗳️ **Multi-Party Ballot:** Supports selection across up to 8 registered parties/candidates.
- ✅ **Vote Confirmation:** Confirm candidate selection before recording the vote in EEPROM.
- 🔑 **PIN Management:** Change voter PIN after authentication.

### ⚙️ Embedded Systems Integration

- 📡 **UART Dual-Port Operations:** UART1 for RFID card scanning; UART0 for event logging and debugging.
- 💾 **I²C Serial EEPROM Interface:** AT24C256 communication for non-volatile record storage.
- ⏱️ **RTC Time Management:** Real-time clock for election start and stop scheduling.

---

## 🚦 System Security & State Logic

| Voter Authentication State | System Action & Response |
| :--- | :--- |
| RFID Card Scanned | Read card ID via UART1 |
| Card Found in EEPROM | Check Active Flag |
| Active Flag = 0x00 | Display "VOTER INACTIVE" and reject |
| Active Flag = 0x01 | Check voting status |
| Voted Flag = 0x01 | Display "ALREADY VOTED" and reject |
| Voted Flag = 0x00 | Prompt for 4-digit voter PIN |
| PIN Correct | Grant ballot access, record vote, and update status |

---

## 🔌 Hardware Requirements

| No. | Component | Model / Specification | Purpose |
| :-: | :--- | :--- | :--- |
| 1 | Microcontroller | NXP LPC2148 (ARM7TDMI-S, 60 MHz) | Core processing and peripheral control |
| 2 | RFID Reader | EM-18 RFID Module (9600 Baud, UART) | Officer and voter RFID scanning |
| 3 | External Memory | AT24C256 Serial I²C EEPROM | Voter records and vote counts |
| 4 | LCD | 20x4 Character LCD | Menus, status messages, and results |
| 5 | Keypad | 4x4 Matrix Keypad | Password entry and candidate selection |
| 6 | Real-Time Clock | LPC2148 On-Chip RTC / External DS1307 | Election timing and start/stop control |
| 7 | Serial Interface | USB-to-UART Bridge (UART0) | System logging and debugging |

---

## 💻 Software Requirements

| No. | Software / Tool | Purpose |
| :-: | :--- | :--- |
| 1 | Keil µVision 4 / 5 | Embedded C development |
| 2 | Keil ARM C Compiler | Program compilation |
| 3 | Proteus VSM | Circuit simulation and verification |
| 4 | Flash Magic | Microcontroller programming and ISP flashing |
| 5 | Embedded C | Application development |
| 6 | UART | Serial communication |
| 7 | I2C | EEPROM communication |

---

## 📍 Pin Configuration

### 🔴 GPIO & Communication Peripherals

| Peripheral | LPC2148 Pin | Function / Target Line |
| :--- | :--- | :--- |
| UART1 (RFID) | P0.9 / RxD1 | Connected to EM-18 TX pin |
| UART0 (Logging) | P0.0 / TxD0 | Serial terminal output (9600 baud) |
| I²C0 (EEPROM) | P0.2 / SCL0 | Serial Clock for AT24C256 |
| I²C0 (EEPROM) | P0.3 / SDA0 | Serial Data for AT24C256 |

### 📺 LCD Configuration

| Peripheral | LPC2148 Pin | Function |
| :--- | :--- | :--- |
| 20x4 LCD | P0.8 – P0.15 | LCD 8-bit Data Bus (D0–D7) |
| LCD | P0.16 | Register Select (RS) |
| LCD | P0.17 | Enable (EN) |

### ⌨️ Keypad Configuration

| Peripheral | LPC2148 Pin | Function |
| :--- | :--- | :--- |
| 4x4 Keypad | P1.16 – P1.19 | Keypad Row Outputs (Row 0 – Row 3) |
| 4x4 Keypad | P1.20 – P1.23 | Keypad Column Inputs (Column 0 – Column 3) |

---

## 📁 Project Structure

```text
SecureBallot-System/
│
├── inc/                          ← Header files & driver APIs
│   ├── types.h                   ← Custom data type definitions (u8, u16, u32)
│   ├── defines.h                 ← Bitwise manipulation macros
│   ├── uart1.h                   ← RFID UART1 communication interface
│   ├── uart0.h                   ← Logging & debugging UART0 interface
│   ├── i2c.h                     ← I2C protocol driver API
│   ├── i2c_eeprom.h              ← AT24C256 EEPROM read/write routines
│   ├── lcd.h                     ← 20x4 LCD display driver API
│   ├── kpm.h                     ← 4x4 Matrix keypad scanner API
│   ├── password.h                ← Password entry and verification API
│   └── data_location_defines.h   ← EEPROM address definitions
│
├── src/                          ← Peripheral driver implementations
│   ├── uart1.c                   ← RFID packet reception routines
│   ├── uart0.c                   ← Serial log transmitter
│   ├── i2c.c                     ← I2C bus start/stop/ack primitives
│   ├── i2c_eeprom.c              ← EEPROM read/write routines
│   ├── lcd.c                     ← LCD control routines
│   ├── kpm.c                     ← Keypad scan and debounce logic
│   └── password.c                ← PIN handling and verification
│
├── apps/                         ← User & Administrative Interfaces
│   ├── Officer_interface.c       ← Administrative menu and election management
│   ├── Voter_interface.c         ← Voter verification and voting interface
│   └── main.c                    ← System initialization and main event loop
│
└── Makefile / .uvproj            ← Keil µVision Build Configuration
```

### 📂 Folder Description

- **inc/** – Contains header files, data types, macros, and driver APIs.
- **src/** – Contains peripheral driver implementations.
- **apps/** – Contains officer interface, voter interface, and main application.
- **Makefile / .uvproj** – Contains build and project configuration.

---

## 🧭 System Workflow

### 👮 Officer Workflow

```text
Officer RFID Card
       |
       v
Receive RFID Data (UART1)
       |
       v
Verify Officer RFID
       |
       v
Enter Officer Password
       |
       v
Officer Menu
       |
       ├── Manage Voters
       ├── Set Election Time
       ├── View Results
       ├── Reset Election
       └── Change Password
```

### 🗳️ Voter Workflow

```text
Voter RFID Card
       |
       v
Receive and Identify Card
       |
       v
Find Voter Record in EEPROM
       |
       v
Check Active Status
       |
       v
Check Voting Status
       |
       v
Enter Voter Password
       |
       v
Voter Menu
       |
       v
Select Party / Candidate
       |
       v
Confirm Vote
       |
       v
Increment Party Count in EEPROM
       |
       v
Mark Voter as Already Voted
```

---

## 🧪 Suggested Test Cases

- ✔️ **Officer Access:** Test authentication with valid and invalid Officer RFID cards and passwords.
- ✔️ **Voter Duplicate Guard:** Cast a vote for a registered voter and scan the same RFID card again.
- ✔️ **Voter Removal:** Deactivate a voter through the Officer menu and attempt to vote with that card.
- ✔️ **Incorrect Credentials:** Enter incorrect PINs during voter/officer authentication.
- ✔️ **Tally & Tie Detection:** Cast equal votes for two candidates and inspect the tie detection output.
- ✔️ **Power Cycle Persistence:** Restart the system and verify that vote counts and voter status are retained in EEPROM.

---

## 🔮 Future Improvements

- 🔐 **Cryptographic PIN Storage:** Hash voter PINs in EEPROM rather than storing plaintext values.
- 🧾 **Audit Trail:** Log voter events with RTC timestamps.
- 🔋 **Power Loss Resilience:** Implement reliable EEPROM write mechanisms to prevent data corruption.
- 🌐 **Wireless Dashboard:** Integrate an ESP32 bridge over UART to monitor election status remotely.

---

## 🎓 Learning Outcomes

- 🛠️ ARM7 LPC2148 hardware peripheral configuration (UART, I²C, RTC, GPIO).
- 💾 Low-level I²C protocol handling for external serial EEPROM read/write routines.
- 📊 Multi-role state machine design for secure embedded applications.
- 📡 Serial interrupt-driven data acquisition via RFID readers.
- 🖥️ Modular Embedded C system development and debugging.
- 🔧 Hardware interfacing and system integration.

---

## 👩‍💻 Author

**Varsha Kalyadapuu**

- Embedded Systems | ARM7 | Embedded C | Microcontroller Interfacing

### 🗳️ SecureBallot

**SecureBallot: RFID-Based Secure Electronic Voting System**

*Developed using Embedded C and ARM7 LPC2148*

Built with ❤️ on ARM7 | LPC2148 | Embedded C

</div>
