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
Select Party
