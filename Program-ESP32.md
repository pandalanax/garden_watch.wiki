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
| RX | RX      |
| TX | TX |
| RESET | | GND | |
| | D0 | | GND|
    Connect Arduino 5volt to esp 32 cam 5 volt.
    Arduino GND to GND
    Arduino RX to Cam board RX & TX to TX
    Arduino reset pin to GND
    ESP 32cam D0 to Gnd