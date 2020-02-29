# Problem
The ESP32-CAM does not have a USB connector. <br>
Normally you program such chip with a FDTI. 
We will do this using another Board (Arduino Uno).

# Setup
## Connection ESP32 cam to Arduino UNO
| Arduino        | ESP32-CAM    | ARDUINO | ESP32-CAM
| ------------- |:-------------:|:-------------:|:-------------:|
| 5V      | 5V |
| GND     | GND      |
| RX | U0R (RX)      |
| TX | U0T (TX) |
| RESET | | GND | |
| | D0 | | GND|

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