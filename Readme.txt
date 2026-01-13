📝 Notes before starting
This project combines ESP8266 NodeMCU (IR Transmitter + OLED menu) with Arduino Uno (IR Receiver + Relays) to control both a TV and home appliances.
👉 Before using the system, capture the HEX codes from your TV remote with an Arduino + IR receiver, then insert them into your code.


✨ Project Showcase: TV Remote + Home Automation System ✨

🔹 Features

Control LG TV (Power, Volume, Navigation, Input) via IR transmitter
Note:I am using Lg tv

Automate appliances (Fans, Lights, Bulbs) with Arduino-controlled relays

OLED display menu with 3-button navigation

IR codes stored in software for both TV and appliances


🔧 Circuit Connections – ESP8266 (IR Transmitter + OLED + Buttons)

Power & Ground

NodeMCU GND → Common ground (OLED, buttons, transistor, 5V supply)

NodeMCU 3V3 → OLED VCC

NodeMCU Vin/5V → IR LED anode (through resistor)


OLED (I2C, 0x3C)

VCC → 3V3

GND → GND

SDA → D1 (GPIO5)

SCL → D2 (GPIO4)


Buttons (INPUT_PULLUP)

Up → D6 (GPIO12) to GND

Down → D7 (GPIO13) to GND

OK → D5 (GPIO14) to GND


IR LED with BC547 driver

IR LED anode → 5V via 33–100Ω resistor

IR LED cathode → BC547 collector

BC547 emitter → GND

D4 (GPIO2) → 1kΩ → BC547 base

(Common ground between 5V supply and NodeMCU is mandatory.)

🔧 Circuit Connections – Arduino Uno (IR Receiver + Relay Module)

IR Receiver (TSOP1838)

VCC → 5V

GND → GND

OUT → D11


Relay Module (5-channel)

VCC → 5V

GND → GND

IN1 → D2 (Fan 1)

IN2 → D3 (Fan 2)

IN3 → D4 (Hall Light)

IN4 → D5 (Outdoor Bulb)

IN5 → D6 (Colour Light)

💻 Step 1: Capture HEX codes from your TV Remote And Add to esp code.
Arduino Uno + TSOP1838 IR receiver → open Serial Monitor → press TV remote buttons → note down HEX codes.
👉 Code here: https://lnkd.in/euiiQTHN

💻 Step 2: ESP8266 Code (Transmitter with OLED menu)
👉 Full code here: https://lnkd.in/eTbZ-XCa


💻 Step 3: Arduino Uno Code (Receiver with Relays)
👉 Full code here: https://lnkd.in/eFQu8ryz

✅ Learning Highlights

Capturing and decoding IR signals with Arduino

Driving relays directly with a module 

Using OLED + buttons for menu navigation on ESP8266

Combining TV control + home automation in a single project