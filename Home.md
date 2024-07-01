Welcome to the ZERO-V1 wiki!
# Welcome to the ZERO V1 Wiki

## Table of Contents
- [Introduction](#introduction)
- [Features](#features)
- [Hardware Components](#hardware-components)
- [Detailed Hardware Description](#detailed-hardware-description)
- [Schematics](#schematics)
- [Software](#software)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Hardware Assembly](#hardware-assembly)
  - [Installation](#installation)
  - [Configuration](#configuration)
- [Usage](#usage)
  - [Mode 1: RTC OLED Clock](#mode-1-rtc-oled-clock)
  - [Mode 2: Deauthentication Attack](#mode-2-deauthentication-attack)
  - [Mode 3: WiFi Beacon Attack](#mode-3-wifi-beacon-attack)
  - [Mode 4: Evil Twin Attack](#mode-4-evil-twin-attack)
  - [Mode 5: Animated Display](#mode-5-animated-display)
- [Advanced Usage](#advanced-usage)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Introduction
ZERO V1 is an innovative, programmable hacker's watch based on the ESP8266 chip. This compact device fits into a wristwatch case like that of a G-Shock and offers five distinct operational modes, including practical uses like a real-time clock and advanced functionalities such as WiFi attacks.

## Features
1. **RTC OLED Clock**: A real-time clock with an intuitive and stylish UI.
2. **Deauthentication Attack**: Disrupts WiFi connectivity of nearby devices.
3. **WiFi Beacon Attack**: Creates multiple fake WiFi networks to confuse nearby devices.
4. **Evil Twin Attack**: Sets up a fake WiFi access point with a web portal to capture credentials.
5. **Animated Display**: Shows a pair of eyes blinking and changing expressions.

## Hardware Components
- **ESP8266 Chip**
- **0.91" I2C OLED Display**
- **RTC Module**
- **1117 3.3V Voltage Regulator**
- **Battery**
- **Push Buttons**
- **Wristwatch Case (e.g., G-Shock)**

## Detailed Hardware Description
### ESP8266 Chip
The heart of the ZERO V1, responsible for handling WiFi communications and running the various attack modes.

### 0.91" I2C OLED Display
Displays the user interface and animations.

### RTC Module
Keeps track of the time for the RTC OLED clock mode.

### 1117 3.3V Voltage Regulator
Ensures the ESP8266 and other components receive a stable 3.3V power supply.

### Battery
Provides power to the entire circuit, making the device portable.

### Push Buttons
Used for mode selection and user interaction.

### Wristwatch Case
Houses all the components, making the device wearable.

## Schematics


## Software
The software for ZERO V1 is written in Arduino C and is designed to leverage the capabilities of the ESP8266. It includes the code for each operational mode and the logic for switching between modes.

## Getting Started

### Prerequisites
- Arduino IDE installed on your computer.
- ESP8266 board package installed in Arduino IDE.
- Basic soldering skills for assembling the hardware.

### Hardware Assembly
1. **ESP8266 Connection**: Solder the ESP8266 chip to a PCB or use a breakout board.
2. **Display Connection**: Connect the 0.91" I2C OLED display to the ESP8266's I2C pins.
3. **RTC Module Integration**: Connect the RTC module to the I2C bus.
4. **Voltage Regulation**: Integrate the 1117 3.3V voltage regulator to ensure stable power.
5. **Button Connection**: Connect push buttons to GPIO pins for mode switching.
6. **Power Setup**: Connect a suitable battery to power the circuit.
7. **Enclosure**: Fit the assembled circuit inside the wristwatch case.

### Installation
1. **Clone the Repository**:
    ```sh
    git clone https://github.com/ANANDHUAJITH/ZERO-V1.git
    ```
2. **Open Project**: Open the project in Arduino IDE.
3. **Board Selection**: Select the correct board (ESP8266) and port from the Tools menu.
4. **Upload Code**: Upload the code to the ESP8266.

### Configuration
After uploading the code, configure the device by setting the time on the RTC module and testing each mode to ensure functionality.

## Usage

### Mode 1: RTC OLED Clock
Displays the current time with an intuitive and stylish UI. The clock is maintained by the RTC module, ensuring accuracy even when the device is powered off.

### Mode 2: Deauthentication Attack
Disrupts WiFi connectivity of nearby devices by sending deauthentication frames. Use this mode responsibly and legally.

### Mode 3: WiFi Beacon Attack
Creates multiple fake WiFi networks to confuse and potentially overload nearby devices.

### Mode 4: Evil Twin Attack
Sets up a fake WiFi access point with a web portal designed to capture credentials from unsuspecting users. This mode should only be used for ethical hacking and educational purposes.

### Mode 5: Animated Display
Shows a simple animation of a pair of eyes blinking and changing expressions, demonstrating the graphical capabilities of the OLED display.

## Advanced Usage

## Troubleshooting
### Common Issues
- **Display Not Working**: Check connections and ensure the OLED display is receiving power.
- **RTC Not Keeping Time**: Verify the RTC module is properly connected and the battery is functional.
- **WiFi Attacks Not Effective**: Ensure the ESP8266 firmware is up-to-date and the device is within range of the target networks.

### FAQs


## Contributing
Contributions are welcome! To contribute:
1. Fork this repository.
2. Create a new branch (`git checkout -b feature-xyz`).
3. Commit your changes (`git commit -m 'Add feature'`).
4. Push to the branch (`git push origin feature-xyz`).
5. Open a pull request.

## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
