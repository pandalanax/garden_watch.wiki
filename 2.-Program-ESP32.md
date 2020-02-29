# Problem
The ESP32-CAM does not have a USB connector. <br>
Normally you program such chip with a FDTI. 
We will do this using another Board (Arduino Uno).

# Setup
## Connection ESP32 cam to Arduino UNO
| Arduino        | ESP32-CAM    | ARDUINO | ESP32-CAM | Explanation |
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| 5V      | 5V | | | The ESP needs power for the chip|
| GND     | GND      | | | To create a circuit we always have to connect - (GND) to - (GND)|
| RX | U0R (RX)      | | | Data Receive line |
| TX | U0T (TX)      | | |  Data Transmit line|
| RESET | | GND      | |     This forbids the Arduino to program its own chip since we want to program the ESP not the Arduino                     |
| | D0 | | GND| This enables Flash mode on the ESP, after flashing this can be disconnected |

![Schematics](https://technoreview85.com/wp-content/uploads/2019/08/web2-1024x608.jpg)

## Flash Settings
Go to Tools and set these settings: <br>
```
Port             > Select Port where arduino is connected
Flash Mode       > QIO
Flash Frequency  > 40MHZ
Partition Scheme > Huge App (3mb No OTA)
Upload speed     > 115200
Programmer       > AVR ISP
```