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

## 📌 Overview

SecureBallot is an embedded voting system designed to secure, automate, and simplify the electoral process.

Built using the NXP LPC2148 ARM7TDMI-S microcontroller, the system integrates RFID card authentication, keypad-based password protection, I2C external EEPROM storage, and an LCD interface.

The system provides separate interfaces for Election Officers and Voters, supporting voter registration, authentication, election management, duplicate voting prevention, and vote counting.

---

## ✨ Key Features

### 👮 Officer Interface (Administrative Mode)

- 🔐 **Officer Authentication:** Verify officer identity using an RFID card and password.
- 👥 **Voter Management:** Add, manage, and deactivate voter records.
- ⏱️ **Election Time Management:** Configure election timing.
- 📊 **Result Display:** Display candidate vote counts and election results.
- 🧹 **Election Reset:** Reset voting information for a new election.
- 🔑 **Password Management:** Change officer authentication password.

### 🗳️ Voter Interface (Polling Mode)

- 🪪 **RFID Identification:** Identify voters using the EM-18 RFID reader.
- 🛑 **Duplicate Voting Prevention:** Prevent registered voters from voting more than once.
- 🔐 **Password Verification:** Authenticate voters using their PIN.
- 🗳️ **Candidate Selection:** Select a party or candidate through the keypad.
- ✅ **Vote Confirmation:** Confirm the selected candidate before recording the vote.
- 💾 **Vote Storage:** Store vote counts and voting status in external EEPROM.

### ⚙️ Embedded Systems Integration

- 📡 **UART Communication:** UART1 for RFID reception and UART0 for debugging.
- 💾 **I2C Communication:** Interface with external AT24C256 EEPROM.
- 🖥️ **LCD Interface:** Display authentication messages, menus, and results.
- ⌨️ **Keypad Interface:** Handle password entry and menu selection.

---

## 🔌 Hardware Requirements

| No. | Component | Model / Specification | Purpose |
|---|---|---|---|
| 1 | Microcontroller | NXP LPC2148 ARM7 | Main processing unit |
| 2 | RFID Reader | EM-18 | Voter identification |
| 3 | RFID Cards | RFID Tags/Cards | Voter authentication |
| 4 | External Memory | AT24C256 EEPROM | Voter records and vote storage |
| 5 | LCD | 20x4 LCD | Display and menu interface |
| 6 | Keypad | 4x4 Matrix Keypad | Password entry and selection |
| 7 | Power Supply | Regulated DC Supply | Power to the system |

---

## 💻 Software Requirements

| No. | Software / Tool | Purpose |
|---|---|---|
| 1 | Keil µVision 4 / 5 | Embedded C development |
| 2 | Keil ARM C Compiler | Program compilation |
| 3 | Proteus VSM | Circuit simulation |
| 4 | Flash Magic | Microcontroller programming |
| 5 | Embedded C | Application development |

---

## 📍 Pin Configuration

### 🔴 GPIO & Communication Peripherals

| Peripheral | LPC2148 Pin | Function / Target Line |
|---|---|---|
| UART1 (RFID) | P0.9 / RxD1 | Connected to EM-18 TX pin |
| UART0 (Logging) | P0.0 / TxD0 | Serial terminal output (9600 baud) |
| I2C0 (EEPROM) | P0.2 / SCL0 | Serial Clock for AT24C256 |
| I2C0 (EEPROM) | P0.3 / SDA0 | Serial Data for AT24C256 |

### 📺 LCD Configuration

| Peripheral | LPC2148 Pin | Function |
|---|---|---|
| 20x4 LCD | P0.8 – P0.15 | LCD 8-bit Data Bus (D0–D7) |
| LCD | P0.16 | Register Select (RS) |
| LCD | P0.17 | Enable (EN) |

### ⌨️ Keypad Configuration

| Peripheral | LPC2148 Pin | Function |
|---|---|---|
| 4x4 Keypad | P1.16 – P1.19 | Keypad Row Outputs (Row 0–Row 3) |
| 4x4 Keypad | P1.20 – P1.23 | Keypad Column Inputs (Column 0–Column 3) |

---

## 🧭 System Workflow

### 📊 Complete System Architecture & Workflow Diagram

The following diagram illustrates the complete SecureBallot system architecture, peripheral connections, EEPROM data storage, key features, Officer Administrative Workflow, and Voter Polling Workflow.

<div align="center">

<img src="images/secureballot-system-workflow.webp" alt="SecureBallot System Architecture and Complete Workflow Diagram" width="100%" />

</div>

### 👮 Officer Workflow

The officer scans the RFID card and enters the four-digit password. After successful authentication, the officer can access the administrative menu to manage voters, configure election timing, view results, reset elections, and change the officer password.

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

The voter scans the RFID card for identification. The system checks the voter record, active status, and previous voting status in EEPROM. After successful PIN verification, the voter can select and confirm a party or candidate. The vote count and voting status are then updated in EEPROM.

```text
Voter RFID Card
       |
       v
Receive RFID Data (UART1)
       |
       v
Identify Voter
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
Increment Vote Count in EEPROM
       |
       v
Mark Voter as Already Voted
```

---

## 📁 Project Directory Structure

```text
SecureBallot-System/
│
├── inc/
│   ├── types.h
│   ├── defines.h
│   ├── uart1.h
│   ├── uart0.h
│   ├── i2c.h
│   ├── i2c_eeprom.h
│   ├── lcd.h
│   ├── kpm.h
│   ├── password.h
│   └── data_location_defines.h
│
├── src/
│   ├── uart1.c
│   ├── uart0.c
│   ├── i2c.c
│   ├── i2c_eeprom.c
│   ├── lcd.c
│   ├── kpm.c
│   └── password.c
│
├── apps/
│   ├── Officer_interface.c
│   ├── Voter_interface.c
│   └── main.c
│
├── images/
│   ├── hardware-setup.jpg
│   ├── proteus-simulation.png
│   └── secureballot-system-workflow.webp
│
└── Makefile / .uvproj
```

### 📂 Folder Description

- **inc/** – Contains header files, data types, macros, and driver APIs.
- **src/** – Contains peripheral driver implementations.
- **apps/** – Contains officer interface, voter interface, and main application.
- **images/** – Contains hardware setup, simulation, and system workflow images.

---

## 🧪 Suggested Test Cases

- ✔️ **Officer Authentication:** Test valid and invalid officer RFID cards and passwords.
- ✔️ **Duplicate Voting Prevention:** Scan the same voter RFID card after casting a vote.
- ✔️ **Voter Deactivation:** Verify that deactivated voters cannot vote.
- ✔️ **Incorrect Credentials:** Test incorrect officer and voter passwords.
- ✔️ **Result Verification:** Check candidate vote counts after voting.
- ✔️ **Tie Detection:** Check election results when candidates receive equal votes.
- ✔️ **Power Cycle Persistence:** Restart the system and verify stored EEPROM information.

---

## 🔮 Future Improvements

- 🔐 **Cryptographic PIN Storage:** Store hashed voter PINs instead of plaintext passwords.
- 🧾 **Audit Trail:** Maintain election activity logs with RTC timestamps.
- 🔋 **Power Loss Protection:** Implement reliable EEPROM write mechanisms.
- 🌐 **Wireless Dashboard:** Integrate an ESP32 module to monitor election status remotely.

---

## 🎓 Learning Outcomes

- Gained practical knowledge of ARM7 LPC2148 microcontroller programming.
- Learned UART and I2C communication protocols.
- Understood external EEPROM read and write operations.
- Developed interrupt-driven RFID data reception.
- Learned LCD and keypad interfacing.
- Implemented password-based authentication.
- Gained experience in modular Embedded C programming.
- Improved hardware interfacing, debugging, and system integration skills.

---

## 👩‍💻 Author

**Varsha Kalyadapuu**

**GitHub:** [Varsha Kalyadapuu](https://github.com/varsha-kalyadapuu)

---

<div align="center">

### 🗳️ SecureBallot

**SecureBallot: RFID-Based Secure Electronic Voting System**

*Developed using Embedded C and ARM7 LPC2148*

</div>
