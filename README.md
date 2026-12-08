# 🗳️ SecureBallot: RFID-Based Secure Electronic Voting System

An embedded voting system prototype developed using the ARM7 LPC2148 microcontroller and Embedded C.

---

## 📌 Overview

SecureBallot is an RFID-based electronic voting system designed to make the voting process secure, simple, and efficient. It is developed using the NXP LPC2148 ARM7TDMI-S microcontroller.

The system uses RFID card authentication, keypad password verification, an LCD display, an external EEPROM, and an RTC to manage voter registration, authentication, voting, and result counting.

It provides separate interfaces for Election Officers and Voters. The system also prevents duplicate voting by maintaining voter status records.

> 💡 **Disclaimer:** SecureBallot is an academic embedded-systems prototype developed to demonstrate microcontroller interfacing, communication protocols, and secure voting concepts.

---

## ✨ Features

### 👮 Officer Interface

- 🔐 **Dual-Factor Authentication:** Officer authentication using an RFID card and a 4-digit password.
- 👥 **Voter Management:** Add, remove, and reactivate voter records.
- ⏱️ **Election Schedule Control:** Set election start and stop times using the RTC.
- 📊 **Result Calculation:** Automatically counts votes and identifies the winning candidate.
- 🤝 **Tie Detection:** Detects ties between candidates.
- 🧹 **System Reset:** Resets voting records for a new election.
- 🔑 **Password Management:** Allows the officer to change the password.

### 🗳️ Voter Interface

- 🪪 **RFID Authentication:** Identifies voters using the EM-18 RFID reader.
- 🛑 **Duplicate Voting Prevention:** Prevents voters from voting more than once.
- 🔐 **PIN Verification:** Requires a 4-digit voter PIN before accessing the ballot.
- 🗳️ **Candidate Selection:** Supports up to 8 registered parties or candidates.
- ✅ **Vote Confirmation:** Allows voters to confirm their selected candidate before submitting the vote.
- 🔑 **PIN Management:** Allows voters to change their PIN after authentication.

### ⚙️ Embedded System Integration

- UART1 communication for RFID card scanning.
- UART0 communication for debugging and system logging.
- I2C communication for external EEPROM interfacing.
- LCD display for menus and status messages.
- Keypad interfacing for password entry and menu navigation.
- RTC-based election scheduling.

---

## 🚦 System Security & State Logic

The system follows a sequence of authentication and verification steps before allowing a voter to cast a vote.

| Condition | System Action |
|---|---|
| RFID card scanned | Read card ID through UART1 |
| Card found | Check voter record |
| Voter inactive | Display "VOTER INACTIVE" |
| Voter already voted | Display "ALREADY VOTED" |
| Voter active and not voted | Request 4-digit PIN |
| Correct PIN entered | Grant ballot access |
| Vote confirmed | Store vote and update voter status |

---

## 🔌 Hardware Requirements

| S.No. | Component | Model / Specification |
|---|---|---|
| 1 | Microcontroller | NXP LPC2148 ARM7TDMI-S |
| 2 | RFID Reader | EM-18 RFID Module |
| 3 | EEPROM | AT24C256 I2C EEPROM |
| 4 | LCD Display | 20×4 Character LCD |
| 5 | Keypad | 4×4 Matrix Keypad |
| 6 | Real-Time Clock | LPC2148 On-Chip RTC / External DS1307 |
| 7 | Serial Interface | USB-to-UART Bridge |
| 8 | Power Supply | Regulated Power Supply |

---

## 💻 Software Requirements

| S.No. | Software / Tool | Purpose |
|---|---|---|
| 1 | Embedded C | Application programming |
| 2 | Keil µVision 4 / 5 | Code development |
| 3 | Keil ARM C Compiler | Compilation |
| 4 | Proteus VSM | Circuit simulation |
| 5 | Flash Magic | Program flashing and debugging |

---

## 📍 Pin Configuration

### GPIO & Communication Peripherals

| Peripheral | LPC2148 Pin | Function |
|---|---|---|
| UART1 (RFID) | P0.9 / RxD1 | Receives RFID data |
| UART0 (Logging) | P0.0 / TxD0 | Serial terminal output |
| I2C0 | P0.2 / SCL0 | EEPROM clock |
| I2C0 | P0.3 / SDA0 | EEPROM data |
| LCD | P0.8 – P0.15 | LCD data lines D0–D7 |
| LCD | P0.16 | Register Select (RS) |
| LCD | P0.17 | Enable (EN) |
| Keypad | P1.16 – P1.19 | Row outputs |
| Keypad | P1.20 – P1.23 | Column inputs |

---

## 📁 Project Structure

```text
SecureBallot-System/
│
├── inc/                          ← Header files & driver APIs
│   ├── types.h                   ← Custom data type definitions
│   ├── defines.h                 ← Bitwise manipulation macros
│   ├── uart1.h                   ← RFID UART1 communication interface
│   ├── uart0.h                   ← Logging and debugging UART0 interface
│   ├── i2c.h                     ← I2C protocol driver API
│   ├── i2c_eeprom.h              ← EEPROM read/write routines
│   ├── lcd.h                     ← LCD display driver API
│   ├── kpm.h                     ← 4×4 keypad scanner API
│   ├── password.h                ← Password entry and verification API
│   └── data_location_defines.h   ← Data location definitions
│
├── src/                          ← Peripheral driver implementations
│   ├── uart1.c                   ← RFID data reception
│   ├── uart0.c                   ← Serial communication
│   ├── i2c.c                     ← I2C communication routines
│   ├── i2c_eeprom.c              ← EEPROM read/write operations
│   ├── lcd.c                     ← LCD control routines
│   ├── kpm.c                     ← Keypad scanning and debounce logic
│   └── password.c                ← Password handling and verification
│
├── apps/                         ← Application interfaces
│   ├── Officer_interface.c       ← Officer menu and management
│   ├── Voter_interface.c         ← Voter authentication and voting
│   └── main.c                    ← System initialization and main loop
│
└── Makefile / .uvproj            ← Build configuration
```

### Folder Description

- **inc:** Contains header files and function declarations.
- **src:** Contains driver implementations for UART, I2C, LCD, keypad, and password handling.
- **apps:** Contains the main application logic for the officer and voter interfaces.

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
Find Voter Record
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
Update Vote Count
       |
       v
Mark Voter as Already Voted
```

---

## 🧪 Suggested Test Cases

- ✔️ **Officer Authentication:** Test valid and invalid officer RFID cards and passwords.
- ✔️ **Voter Authentication:** Verify registered voter RFID cards and PINs.
- ✔️ **Duplicate Voting Prevention:** Try scanning the same voter card after voting.
- ✔️ **Voter Removal:** Deactivate a voter and check whether access is rejected.
- ✔️ **Incorrect Password:** Enter an incorrect PIN and verify the system response.
- ✔️ **Result Calculation:** Cast votes for different candidates and verify the result.
- ✔️ **Tie Detection:** Check the result when two candidates receive equal votes.
- ✔️ **Power Cycle Test:** Restart the system and verify whether stored voting records remain available.

---

## 🔮 Future Improvements

- 🔐 Implement encrypted PIN storage for improved security.
- 🧾 Maintain an election audit log with timestamps.
- 🔋 Improve data protection during unexpected power failures.
- 🌐 Integrate a wireless dashboard for remote election monitoring.

---

## 🎓 Learning Outcomes

- Gained practical knowledge of ARM7 LPC2148 microcontroller programming.
- Learned Embedded C programming and modular software development.
- Understood UART and I2C communication protocols.
- Gained experience in RFID interfacing and serial communication.
- Learned LCD and matrix keypad interfacing.
- Understood EEPROM data storage and retrieval.
- Improved knowledge of embedded system design, testing, and debugging.

---

## 👨‍💻 Author

**Varsha Kalyadapuu**

Embedded Systems | ARM7 | Embedded C | Microcontroller Interfacing

---

<p align="center">
  Built with ❤️ using ARM7 | LPC2148 | Embedded C
</p>
