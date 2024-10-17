# Manual for setting up the ESP32 steppermotor control with telegram.

## Overview
This project allows you to control a 28BYJ-48 stepper motor using commands sent to a Telegram bot. The ESP32 receives commands via Wi-Fi, moves the motor in the specified direction, and displays relevant information on the built in TFT screen of this specific ESP32.

## Components Required
### Hardware
- ESP32 (there are specifics for the LILYGO TTGO T-Display ESP32)
- 28BYJ-48 stepper motor
- ULN2003 steppermotor driver board
- Power supply (5V) for the motor
- Jumper wires
- Breadboard (optional)
- A smile

### Software
- Arduino IDE
- Libraries:
  - `WiFi`
  - `WiFiClientSecure`
  - `UniversalTelegramBot`
  - `AccelStepper`
  - `TFT_eSPI`


## Steps to set up the project

### Step 1: Install Arduino IDE
1. Download and install the Arduino IDE from [the official Arduino website](https://www.arduino.cc/en/software).

### Step 2: Set up ESP32 in Arduino IDE
1. Open the Arduino IDE.
2. Go to `File` > `Preferences`.
3. In the "Additional Board Manager URLs" field, add the following URL:
https://dl.espressif.com/dl/package_esp32_index.json
![image](https://github.com/user-attachments/assets/3008067c-b35c-4fe0-ac0f-b63281929822)
4. Click `OK`.
5. Go to `Tools` > `Board` > `Boards Manager`.
6. Search for "ESP32" and install the latest version.

![image](https://github.com/user-attachments/assets/79e8cc1b-c5e2-41a9-b2e6-554f768956f5)

### Step 3: Install required libraries
1. Go to `Sketch` > `Include Library` > `Manage Libraries`.
2. Search for and install the following libraries:
- `UniversalTelegramBot` By Brian Lough
- `AccelStepper` By Mike McCauley
- `TFT_eSPI` By Bodmer
![image](https://github.com/user-attachments/assets/7cc23f4e-5ad1-4ea2-a7ab-62740da4243f)
![image](https://github.com/user-attachments/assets/c64b95d8-8152-4fbb-abf9-af45774f95cd)
![image](https://github.com/user-attachments/assets/19cba635-7a5e-4959-9479-3f7e9477ec80)



### Step 4: Modify TFT_eSPI library
1. **Recommended Text Editor**:
- [Download ](https://notepad-plus-plus.org/downloads/v8.7/) and use Notepad++ for editing the library files. Notepad++ is recommended as the normal Windows notepad can sometimes cause unexpected errors when handling code. 

![image](https://github.com/user-attachments/assets/27ab8c6b-cd7b-48da-9db0-182e5091b2e9)

2. **Edit the User_Setup_Select.h File**:
- Navigate to the library location, usually found at:
  ```
  /Users/./Documents/Arduino/libraries/TFT_eSPI
  ```
- **Comment out the default setup**: Add `//` in front of the line:
  ```cpp
  // #include <User_Setup.h> // Default setup is root library folder
  ```
- **Uncomment the TTGO T-Display setup**: Remove `//` in front of the line:
  ```cpp
  #include <User_Setups/Setup25_TTGO_T_Display.h> // Setup file for ESP32 and TTGO T-Display ST7789V SPI bus TFT
  ```
- **Save these changes**.

### Step 5: Wiring the components 
#### Connect the ULN2003 steppermotor driver to the ESP32
- Connect IN1 of the steppermotor driver to Pin 38. 
- Connect IN2 of the steppermotor driver to Pin 39. 
- Connect IN3 of the steppermotor driver to Pin 32. 
- Connect IN4 of the steppermotor driver to Pin 33. 
- Connect the power supply to the stepper motor (typically +5V).
- **WARNING: !!!!DO NOT USE THE 5V OUT OF THE ESP32 BUT USE A SEPERATE POWERSUPPLY YOU WILL KILL YOUR BOARD IF YOU DONT!!!!** (You can use 5V batteries for this)
![WhatsApp Image 2024-10-17 at 16 44 22_760592eb](https://github.com/user-attachments/assets/90ac69e7-5d12-4672-81f1-d07008b55f3d)
- Connect the stepper motor to the steppermotor driver board.
![esp32-uln2003-28byj-48-stepper-motor](https://github.com/user-attachments/assets/90340a75-086c-490d-a89a-12f1a4142d9a)
![WhatsApp Image 2024-10-17 at 16 44 21_6503ba3e](https://github.com/user-attachments/assets/1c2d325c-24e5-40f1-94d3-5799d3037f50)
![WhatsApp Image 2024-10-17 at 16 44 21_528bfe5d](https://github.com/user-attachments/assets/871f9c52-5393-4b52-aacf-1e9da889a5c1)
Note. The esp is also grounded to the power supply as shown in the wiring diagram.

### Step 6: Configure your wifi and telegram bot
1. Replace the following lines in the code with your Wi-Fi credentials and Telegram Bot Token:
```cpp
const char* ssid = "Kerkstraat 459/2"; // Replace with your SSID
const char* password = "Linzensoepislekker"; // Replace with your WiFi password
const char* botToken = "your_bot_token"; // Replace with your Bot Token
```
### Step 7: The serial monitor
1. After uploading the code, open the serial monitor (`Tools` > `Serial Monitor`).
2. Set the baud rate to `115200`.
3. If you send `clockwise` and `counterclockwise` the stepper motor should turn clockwise or counterclockwise this will show up in the serial monitor and on the tft screen
![WhatsApp Image 2024-10-17 at 16 44 19_9d6547b7](https://github.com/user-attachments/assets/59b4a46f-533e-467b-a7aa-2a642eb23c5e)
![image](https://github.com/user-attachments/assets/a6351333-0912-4887-affe-c6a46ad281e8)
