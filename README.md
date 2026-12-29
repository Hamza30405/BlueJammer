
::: {align="center"} # 🛰️ BlueJammer <div align="center"> ### Dual-Board RF Research Platform ![Project Type](https://img.shields.io/badge/Project-Academic%20Research-blue) ![Platform](https://img.shields.io/badge/Platform-ESP32%20%7C%20BW16-orange) ![Status](https://img.shields.io/badge/Status-Completed-success) ![Purpose](https://img.shields.io/badge/Purpose-Educational%20Only-red) *An embedded-systems and wireless-communication graduation project* </div> *An embedded-systems and wireless-communication graduation project* `<img src="assets/bluejammer-3d.png" alt="BlueJammer 3D layout" width="620">`{=html} :::

    !WARNING!WARNING Educational and research use only. BlueJammer was
    developed as a supervised academic project to study embedded systems
    and wireless communication in a controlled laboratory environment. RF
    jamming and signal disruption can be illegal and may interfere with
    licensed, safety-critical, and emergency communications. This project
    must not be operated outside an appropriately authorized and
    controlled environment.

📖 Project Overview

BlueJammer-V2 is a dual-board embedded research platform built around
the ESP32-WROOM-32U and Ai-Thinker BW16 (RTL8720DN). It is the
successor to the original ESP32-BlueJammer and features a redesigned
architecture, a browser-based interface, a 128×64 OLED display, and UART
communication between the two boards.

The project was designed and developed end to end, covering embedded
software, electronics, custom PCB design, hardware assembly, and a
web-based user interface.
🧩 System Architecture

The platform uses two boards, each assigned a dedicated role.

Board Main role

ESP32-WROOM-32U Main embedded controller, display,
and hardware status management
Ai-Thinker BW16 (RTL8720DN) Wireless access point, web
interface, and UART communication
management

The boards communicate through a bidirectional UART link. The
communication layer includes heartbeat monitoring, command
acknowledgement, and link-status detection.
✨ Main Features
1. Embedded Controller --- ESP32

    Dedicated hardware-control architecture.
    OLED status display.
    Physical button and LED feedback.
    Independent software tasks for system functions.
    Hardware-module connection monitoring.

2. Web Interface --- BW16

    Browser-based control and configuration dashboard.
    Live system-status updates.
    Hardware-module status indicators.
    Serial-monitor view for diagnostic output.
    Command-history log.
    Wireless access-point configuration panel.
    OLED configuration panel.
    Startup preferences.
    UART connection-error notification.
    Automatic access-point timeout.
    Safety notification for wireless configuration changes.

3. OLED Display

Display: SSD1306, 128×64, I²C

    Boot screen.
    Live system-status indicators.
    Current operating-state screen.
    Settings status.
    Connection-timeout countdown.
    Adjustable brightness.
    Configurable screen timeout and fade effect.
    Wake-up through the physical button.

4. LED Status Feedback

The BW16 onboard RGB LED provides visual feedback about the device
state.

LED indication Meaning

Slow blue breathing Waiting for a web connection
Solid mode colour An operating state is selected
Red breathing Idle
Cyan breathing Settings panel is open
Cyan strobe Browser connected
Green/orange/red blinking Access-point shutdown countdown
Rapid red and blue flashing Access point shutting down
Warning pattern ESP32 UART connection unavailable
Three green flashes UART connection restored
5. UART Communication

Both boards use a bidirectional heartbeat mechanism to monitor the
connection. The system detects communication failures and reports them
through the web interface and LED indicators. The connection status is
monitored continuously, and recovery is detected when communication is
restored.
🧰 Hardware Requirements
Core Components

Component Quantity Notes

ESP32-WROOM-32 1 Main controller

Ai-Thinker BW16 1 RTL8720DN-based board

NRF24L01+ modules 1--4 Radio modules used in
the research platform

SSD1306 OLED 128×64 1 I²C display

External LED 1 Status indication
Decoupling capacitors As required Power-noise reduction
for radio modules
Power Considerations

    The boards use a shared ground reference.
    Supply-voltage compatibility must be checked for every module.
    Radio modules can be sensitive to power-supply noise; appropriate
    decoupling is important.
    Verify the current requirements and regulator capacity before
    powering the assembled hardware.

💻 Firmware and Software

The project contains firmware for both controller boards, along with the
web-interface software and supporting project assets.
Firmware Package

The repository includes a pre-compiled firmware package and supporting
flashing utilities. Refer to the repository's firmware directory and the
board vendors' official documentation for authorized development and
maintenance procedures.
🚀 First-Time Setup

At a high level, initial setup consists of:

    Review the project documentation and safety notice.
    Inspect the assembled hardware and verify power integrity.
    Prepare the required development environment.
    Install the appropriate firmware using the board vendors' documented
    procedures.
    Power up the boards in accordance with the hardware design.
    Connect to the platform's web interface.
    Check the OLED, LED, and communication-status indicators.

    Important: Do not enable or operate RF-disruption functionality.
    Any RF testing must take place only in a properly shielded, authorized
    laboratory environment.

🖥️ Web Interface

The web dashboard provides access to the platform's monitoring and
configuration features.

Interface section Purpose

System status View the current device state
Hardware status Monitor connected-module availability
Serial monitor View diagnostic output
Command log Review interface command history
Access-point settings Configure supported network settings
OLED settings Adjust display preferences
Preferences Configure startup behaviour
UART notification Identify communication-link errors
🛠️ Troubleshooting

Issue Checks

OLED does not turn on Inspect the display connection, I²C
configuration, and brightness
setting.

A hardware module is not detected Check its physical connection,
power supply, and decoupling.

BW16 UART connection is unavailable Check the UART wiring, shared
ground, and board configuration.

Web interface does not load Confirm that the client is
connected to the device's access
point and that the access point is
active.
Serial output stops after wireless Review the board SDK documentation
startup and restart the serial monitor if
necessary.
🖼️ Gallery
::: {align="center"} -------------------------------------------------------------------------------------------------------------------------------------------------------------------- Assembled Device Custom PCB -------------------------------------------------------------------------------------- ----------------------------------------------------------------------------- `<img src="assets/bluejammer-device.jpg" width="340" alt="Assembled device">`{=html} `<img src="assets/bluejammer-pcb.jpg" width="340" alt="Custom PCB">`{=html} -------------------------------------------------------------------------------------------------------------------------------------------------------------------- :::::: {align="center"} `<img src="assets/bluejammer-hero.png" alt="BlueJammer key visual" width="460">`{=html} :::

A one-page project brochure is available at
bluejammer-brochure.pdf.
👥 Team

    Hazem Elsayed Elsayed
    Mohammed Ehab Mohammed
    Nader Abdelbaset Abdelkhaleq
    Omar Ahmed Saeed

Supervisor: Assoc. Prof. Dr. Eng. Mohammed Torad
🙏 Acknowledgements

Special thanks to Eng. Abdelrahman Amr and Eng. Ahmed Gamal
Abdelaziz for their technical support and valuable efforts in PCB
manufacturing.
📜 License and Notice

See LICENSE.

This repository documents a completed academic project and is shared as
a portfolio and project showcase. It is provided for educational
purposes only.
