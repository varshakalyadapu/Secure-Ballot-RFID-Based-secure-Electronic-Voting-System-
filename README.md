# 🗳️ Secure Ballot: RFID-Based Secure Electronic Voting System

## 📌 Project Overview

The **RFID-Based Secure Electronic Voting System (SecureBallot)** is an embedded system designed to provide a secure, reliable, and user-friendly electronic voting process.

The system uses RFID technology to identify voters, password-based authentication to verify their identity, and external EEPROM memory to store voter information and election results.

It is developed using the **NXP LPC2148 ARM7 microcontroller** and **Embedded C programming**.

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
│   └── proteus-simulation.png
│
└── Makefile / .uvproj
```

### Folder Description

- **inc/** – Contains header files, custom data types, macros, and peripheral driver APIs.
- **src/** – Contains peripheral driver implementations.
- **apps/** – Contains officer interface, voter interface, and main application.
- **images/** – Contains hardware setup photographs and Proteus simulation screenshots.

---

## 🧭 System Workflow

### 👮 Officer Workflow

The officer is authenticated using an RFID card and password. After successful authentication, the officer can access administrative functions.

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

The voter scans an RFID card to verify their identity. After successful authentication, the voter can cast their vote.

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

## 💻 Software and Hardware Requirements

| Component | Description |
|:---|:---|
| Microcontroller | NXP LPC2148 |
| Processor | ARM7TDMI-S |
| Clock Frequency | 60 MHz |
| Programming Language | Embedded C |
| IDE | Keil µVision 4 / 5 |
| Compiler | Keil ARM C Compiler |
| Simulation Tool | Proteus VSM |
| Flashing Tool | Flash Magic |
| RFID Communication | UART1 |
| Debugging Communication | UART0 |
| External Memory | AT24C256 EEPROM |
| Display | 20x4 LCD |
| Input Device | 4x4 Matrix Keypad |
| Communication Protocols | UART and I2C |

---

## ⚙️ Main Features

- RFID-based voter identification.
- Password-based officer authentication.
- Password-based voter authentication.
- Voter registration and management.
- Prevention of duplicate voting.
- Voter activation and deactivation.
- Election time management.
- Vote count storage in external EEPROM.
- Election result display.
- Election reset functionality.
- Password change functionality.

---

## 🧪 Suggested Test Cases

1. **Officer Authentication:** Verify officer access using valid and invalid RFID cards and passwords.
2. **Duplicate Voting Prevention:** Cast a vote using a registered RFID card and scan the same card again to verify that duplicate voting is prevented.
3. **Voter Deactivation:** Deactivate a voter through the officer menu and verify that the deactivated voter cannot participate in the election.
4. **Incorrect Password:** Enter an incorrect PIN during officer or voter authentication and verify that access is denied.
5. **Result Verification:** Cast votes for different candidates and verify that the displayed results match the stored vote counts.
6. **Tie Detection:** Cast equal votes for two candidates and check whether the system identifies the tie correctly.
7. **Power Cycle Persistence:** Restart the system and verify whether voter records, voting status, and vote counts are retained in EEPROM.

---

## 📷 System Screenshots and Hardware Setup

### Hardware Setup

![SecureBallot Hardware Setup](images/hardware-setup.jpg)

### Proteus Simulation

![SecureBallot Proteus Simulation](images/proteus-simulation.png)

---

## 🔮 Future Improvements

- **Cryptographic PIN Storage:** Store hashed voter PINs instead of plaintext passwords.
- **Audit Trail:** Maintain election activity logs with RTC timestamps.
- **Power Loss Protection:** Implement reliable EEPROM write mechanisms to reduce data corruption.
- **Wireless Dashboard:** Integrate an ESP32 module to monitor election status remotely.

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

## 👩‍💻 Technologies Used

**Embedded C** | **ARM7 LPC2148** | **UART** | **I2C** | **RFID** | **EEPROM** | **LCD** | **Keypad** | **Keil µVision** | **Proteus** | **Flash Magic**

---

## 📌 Project Information

| Details | Information |
|:---|:---|
| Project Name | Secure Ballot |
| Project Title | RFID-Based Secure Electronic Voting System |
| Microcontroller | NXP LPC2148 ARM7 |
| Programming Language | Embedded C |
| Communication Protocols | UART and I2C |
| External Memory | AT24C256 EEPROM |
