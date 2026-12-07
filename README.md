🔐 SecureBallot-System

📁 Project Directory Structure

SecureBallot-System/
│
├── inc/                          ← Header files & driver APIs
│   ├── types.h                   ← Custom data type definitions (u8, u16, u32)
│   ├── defines.h                 ← Bitwise manipulation macros
│   ├── uart1.h                   ← RFID UART1 communication interface
│   ├── uart0.h                   ← Logging & debugging UART0 interface
│   ├── i2c.h                     ← I²C protocol driver API
│   ├── i2c_eeprom.h              ← AT24C256 EEPROM read/write routines
│   ├── lcd.h                     ← 20x4 LCD display driver API
│   ├── kpm.h                     ← 4x4 Matrix keypad scanner API
│   ├── password.h                ← Password entry & masked verification API
│   └── data_location_defines.h   ← EEPROM address offsets and status flags
│
├── src/                          ← Peripheral driver implementations
│   ├── uart1.c                   ← RFID packet reception routines
│   ├── uart0.c                   ← Serial log transmitter
│   ├── i2c.c                     ← I²C bus start/stop/ack primitives
│   ├── i2c_eeprom.c              ← Byte and page read/write routines
│   ├── lcd.c                     ← HD44780 LCD control routines
│   ├── kpm.c                     ← Keypad scan & debounce logic
│   └── password.c                ← Masked PIN handling & verification
│
├── apps/                         ← User & Administrative Interfaces
│   ├── Officer_interface.c       ← Administrative menu, timing, & tallying
│   ├── Voter_interface.c         ← Voter verification, voting menu, & flag updates
│   └── main.c                    ← System initialization & main event loop
│
└── Makefile / .uvproj            ← Keil µVision Build Configuration

---

🧭 System Workflow

👮 Officer Workflow

🗳️ Voter Workflow

Voter RFID Card
│
v
Receive and Identify Card
│
v
Find Voter Record in EEPROM
│
v
Check Active Status
│
v
Check Voting Status
│
v
Enter Voter Password
│
v
Voter Menu
│
v
Select Party/Candidate
│
v
Confirm Vote
│
v
Increment Party Count in EEPROM
│
v
Mark Voter as Already Voted

---

💻 Software and Tools

Tool / Software| Purpose / Details
IDE| Keil µVision 4 / 5 (ARM-MDK)
Compiler| Keil ARM C Compiler
Microcontroller| NXP LPC2148 (ARM7TDMI-S @ 60 MHz)
Simulation Tool| Proteus VSM (Simulation & Circuit Verification)
Flash Tool| Flash Magic (UART0 ISP Flashing)
Language| Embedded C

---

🧪 Suggested Test Cases

- ✔️ Officer Access: Test authentication with valid vs. invalid Officer RFID cards and passwords.
- ✔️ Voter Duplicate Guard: Cast a vote for a registered user and attempt to scan the same RFID card again.
- ✔️ Voter Removal: Deactivate a voter record through the Officer menu and attempt to vote with that card.
- ✔️ Incorrect Credentials: Enter incorrect PINs during voter/officer authentication and verify lock-out behavior.
- ✔️ Tally & Tie Detection: Cast equal votes for two candidates and inspect the tie detection output on the Officer results screen.
- ✔️ Power Cycle Persistence: Disconnect power mid-election and verify that vote counts and voter status flags persist in EEPROM upon reboot.

---

📷 System Screenshots & Hardware Setup

![SecureBallot Hardware Setup](images/hardware-setup.jpg)
![SecureBallot Proteus Simulation](images/proteus-simulation.png)

(Place your images in an "images/" directory within the repository).

---

🔮 Future Improvements

- 🔐 Cryptographic PIN Storage: Hash voter PINs in EEPROM rather than storing plaintext values.
- 🧾 Audit Trail: Log all voter events with RTC timestamps to an encrypted transaction log.
- 🔋 Power Loss Resilience: Implement atomic double-buffered EEPROM writes to prevent data corruption during mid-write power loss.
- 🌐 Wireless Dashboard: Integrate an ESP32 bridge over UART to broadcast live election status to a remote monitoring site.

---

🎓 Learning Outcomes

- 🛠️ ARM7 LPC2148 hardware peripheral configuration (UART, I²C, RTC, GPIO).
- 💾 Low-level I²C protocol handling for external serial EEPROM read/write routines.
- 📊 Multi-role state machine design for secure embedded applications.
- 📡 Serial interrupt-driven data acquisition via RFID readers.
- 🖥️ Modular Embedded C system development and debugging.

---# Secure-Ballot-RFID-Based-secure-Electronic-Voting-System-
This project uses RFID cards to identify and authenticate voters. After verification, voters can cast their votes. The system prevents duplicate voting and makes the voting process secure, easy, and efficient.
