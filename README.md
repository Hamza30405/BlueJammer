
<div align="center">
🛰️ BlueJammer
Dual-Board RF Research Platform

An embedded-systems and wireless-communication graduation project
</div><div align="center"> <img src="assets/bluejammer-3d.png" alt="BlueJammer 3D layout" width="620"> </div>

    [!WARNING]
    Educational and research use only. BlueJammer was developed as a supervised academic project to study embedded systems and wireless communication in a controlled laboratory environment. RF jamming and signal disruption can be illegal and may interfere with licensed, safety-critical, and emergency communications. This project must not be operated outside an appropriately authorized and controlled environment.

📖 Project Overview

BlueJammer-V2 is a dual-board embedded research platform built around the ESP32-WROOM-32U and Ai-Thinker BW16 (RTL8720DN). It is the successor to the original ESP32-BlueJammer and features a redesigned architecture, a browser-based interface, a 128×64 OLED display, and UART communication between the two boards.

The project was designed and developed end to end, covering embedded software, electronics, custom PCB design, hardware assembly, and a web-based user interface.
🧩 Architecture

BlueJammer-V2 is organized around two controller boards with separate responsibilities.
Board	Role
ESP32-WROOM-32U	Embedded controller, local display, physical user input, and hardware-status monitoring
Ai-Thinker BW16 (RTL8720DN)	Wireless access point, browser dashboard, and communication coordinator
Hardware Architecture

The following diagram shows the high-level relationship between the main system components.

The boards exchange status and control information over a bidirectional UART connection. The communication layer includes heartbeat monitoring, command acknowledgement, and link-status reporting.
✨ Features
1. Embedded Controller — ESP32

    Dedicated embedded-control architecture.
    Local OLED status display.
    Physical button and LED feedback.
    Separate software tasks for interface, communication, and display responsibilities.
    Peripheral connection and system-status monitoring.

2. Web Interface — BW16

    Browser-based dashboard.
    Live system-status updates.
    Hardware-status indicators.
    Serial diagnostic monitor.
    Command-history log.
    Wireless access-point configuration panel.
    OLED configuration panel.
    Startup preferences.
    UART connection-error notification.
    Automatic access-point timeout.
    Safety notifications for wireless configuration changes.

3. OLED Display

Display: SSD1306, 128×64, I²C

    Boot screen.
    Live system-status indicators.
    Current system-state screen.
    Settings status.
    Connection-timeout countdown.
    Adjustable brightness.
    Configurable screen timeout and fade effect.
    Wake-up through the physical button.

4. BW16 LED Feedback

The onboard RGB LED provides visual feedback about the system state.
LED indication	Meaning
Slow blue breathing	Waiting for a web connection
Solid status colour	System state indicator
Red breathing	Idle
Cyan breathing	Settings panel is open
Cyan strobe	Browser connected
Green/orange/red blinking	Access-point shutdown countdown
Rapid red and blue flashing	Access point shutting down
Warning pattern	ESP32 communication link unavailable
Three green flashes	ESP32 link restored
5. UART Communication

Both boards use a bidirectional heartbeat mechanism to monitor the connection. Communication failures are reported through the web interface and LED indicators. The connection is monitored continuously, and recovery is detected when communication is restored.
🧰 Hardware Requirements
Core Components
Component	Quantity	Notes
ESP32-WROOM-32	1	Any module that covers the required pinout
Ai-Thinker BW16	1	RTL8720DN, 5GHz capable
NRF24L01+ modules	1–4	With 10µF capacitor on each VCC/GND
SSD1306 OLED 128×64	1	I²C, address 0x3C (or 0x3D, configurable)
LED	1	External, connected to GPIO27
Decoupling capacitors	1–4	10µF electrolytic, one per NRF module
Power
Item	Description
Shared supply	Both boards share 3.3V and GND
BW16 power	The BW16 can be powered directly from the ESP32's 3V3 rail
Power stability	NRF24L01 modules are sensitive to power noise; the 10µF capacitor on each module is not optional
🔌 Hardware Interfaces

The system uses several standard interfaces to connect its controller boards and peripherals.
Interface	Connected components	Purpose
UART	ESP32 ↔ BW16	Inter-board status and command communication
SPI	ESP32 ↔ RF research modules	Peripheral data interface
I²C	ESP32 ↔ OLED display	Display data and configuration
GPIO	ESP32 ↔ Button and status LED	Local input and status indication
Power	Main boards and peripherals	Regulated power distribution and common ground

    Integration note: Refer to the board manufacturers' documentation and the project's approved schematic for electrical ratings, connector definitions, and safe hardware integration. Verify voltage compatibility and power requirements before connecting modules.

💻 Firmware and Software

The project contains firmware for both controller boards, along with the web-interface software and supporting project assets.
Firmware Package

The repository includes a pre-compiled firmware package and supporting flashing utilities. Refer to the repository’s firmware directory and the board vendors’ official documentation for authorized development and maintenance procedures.
🚀 First-Time Setup

At a high level, initial setup consists of:

    Review the project documentation and safety notice.
    Inspect the assembled hardware and verify power integrity.
    Prepare the required development environment.
    Install the appropriate firmware using the board vendors’ documented procedures.
    Power up the boards in accordance with the hardware design.
    Connect to the platform’s web interface.
    Check the OLED, LED, and communication-status indicators.

    Important: Do not enable or operate RF-disruption functionality. Any RF testing must take place only in a properly shielded, authorized laboratory environment.

🖥️ Web Interface

The web dashboard provides access to the platform’s monitoring and configuration features.
Interface section	Purpose
System status	View the current device state
Hardware status	Monitor connected-module availability
Serial monitor	View diagnostic output
Command log	Review interface command history
Access-point settings	Configure supported network settings
OLED settings	Adjust display preferences
Preferences	Configure startup behaviour
UART notification	Identify communication-link errors
🛠️ Troubleshooting
Issue	Checks
OLED does not turn on	Inspect the display connection, I²C configuration, and brightness setting.
A hardware module is not detected	Check its physical connection, power supply, and decoupling.
BW16 UART connection is unavailable	Check the UART wiring, shared ground, and board configuration.
Web interface does not load	Confirm that the client is connected to the device’s access point and that the access point is active.
Serial output stops after wireless startup	Review the board SDK documentation and restart the serial monitor if necessary.
🖼️ Gallery
<table> <tr> <th width="33%">Assembled Device</th> <th width="33%">Custom PCB</th> <th width="33%">Project Overview</th> </tr> <tr> <td align="center" valign="top"> <img src="assets/bluejammer-device.jpg" alt="Assembled BlueJammer device" width="100%"> </td> <td align="center" valign="top"> <img src="assets/bluejammer-pcb.jpg" alt="Custom BlueJammer PCB" width="100%"> </td> <td align="center" valign="top"> <img src="assets/bluejammer-hero.png" alt="BlueJammer project visual" width="100%"> </td> </tr> </table>

A one-page project brochure is available at bluejammer-brochure.pdf.
📜 License and Notice

See LICENSE.

This repository documents a completed academic project and is shared as a portfolio and project showcase. It is provided for educational purposes only.
