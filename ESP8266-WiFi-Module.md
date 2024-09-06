# Overview
The ESP8266 has two UART interfaces, UART0 and UART2, that support asynchronous communication (RS232 and RS485) at up to 4.5 Mbps. UART0 (TXD0, RXD0, RST0, and CTS0 pins) is used for communication. UART1 (TXD1 pin) only features a data transmit signal and is typically used for printing logs.
![ESP8266 Pinout](https://camo.githubusercontent.com/577a572f6be47618e37c666a8e7639f96a322a4cd8117ddd6ebccb0658718803/68747470733a2f2f692e696d6775722e636f6d2f4251736c5548622e706e67)
# ESP8266 Features
* Low cost, compact and powerful Wi-Fi Module
* Power Supply: +3.3V only
* Current Consumption: 100mA
* I/O Voltage: 3.6V (max)
* I/O source current: 12mA (max)
* Built-in low power 32-bit MCU @ 80MHz
* 512kB Flash Memory
* Can be used as Station or Access Point or both combined
* Supports Deep sleep (<10uA)
* Supports serial communication hence compatible with many development platform like Arduino
# How to use the ESP8266 Module
There are so many methods and IDEs available to with ESP modules, but the most commonly used on is the Arduino IDE. So let us discuss only about that further below.
The ESP8266 module works with 3.3V only, anything more than 3.7V would kill the module hence be cautions with your circuits. The best way to program an ESP-01 is by using the FTDI board that supports 3.3V programming. If you don’t have one it is recommended to buy one or for time being you can also use an Arduino board. One commonly problem that every one faces with ESP-01 is the powering up problem. The module is a bit power hungry while programming and hence you can power it with a 3.3V pin on Arduino or just use a potential divider. So it is important to make a small voltage regulator for 3.31v that could supply a minimum of 500mA. One recommended regulator is the LM317 which could handle the job easily. A simplified circuit diagram for using the ESP8266-01 module is given below
![How to use the ESP8266 Module](https://camo.githubusercontent.com/cfe3656add74474e7d941c7b2643d5a3e70a8362e2c1fc1b9c979b94f546b7fc/68747470733a2f2f692e696d6775722e636f6d2f3338736939536b2e706e67)
# Applications
* IOT Projects
* Access Point Portals
* Wireless Data logging
* Smart Home Automation
* Learn basics of networking
* Portable Electronics
* Smart bulbs and Sockets