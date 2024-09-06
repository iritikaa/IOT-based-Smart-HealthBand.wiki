# Arduino Uno RV3
![Arduino Uno RV3](https://camo.githubusercontent.com/514c3e3bbe1e155f8a9770e6fef386cd989d372256656d1f751faa3d3ce89030/68747470733a2f2f692e696d6775722e636f6d2f6d514b323161782e6a7067)
# Arduino Uno RV3 Pin Diagram
![Arduino Uno RV3 Pin Diagram](https://camo.githubusercontent.com/73222dfce9c5cf698be4f93cc8835b6268fc73d55a3df46f52ab9ad0b6720ca1/68747470733a2f2f692e696d6775722e636f6d2f7a79424733314c2e706e67)
# Other Arduino Boards
Arduino Nano, Arduino Pro Mini, Arduino Mega, Arduino Due, Arduino Leonardo.
# Overview
Arduino Uno is a microcontroller board based on 8-bit ATmega328P microcontroller. Along with ATmega328P, it consists other components such as crystal oscillator, serial communication, voltage regulator, etc. to support the microcontroller. Arduino Uno has 14 digital input/output pins (out of which 6 can be used as PWM outputs), 6 analog input pins, a USB connection, A Power barrel jack, an ICSP header and a reset button.
# How to use Arduino Board
The 14 digital input/output pins can be used as input or output pins by using pinMode(), digitalRead() and digitalWrite() functions in arduino programming. Each pin operate at 5V and can provide or receive a maximum of 40mA current, and has an internal pull-up resistor of 20-50 KOhms which are disconnected by default. Out of these 14 pins, some pins have specific functions as listed below:

* Serial Pins 0 (Rx) and 1 (Tx): Rx and Tx pins are used to receive and transmit TTL serial data. They are connected with the corresponding ATmega328P USB to TTL serial chip.
* External Interrupt Pins 2 and 3: These pins can be configured to trigger an interrupt on a low value, a rising or falling edge, or a change in value.
* PWM Pins 3, 5, 6, 9 and 11: These pins provide an 8-bit PWM output by using analogWrite() function.
* SPI Pins 10 (SS), 11 (MOSI), 12 (MISO) and 13 (SCK): These pins are used for SPI communication.
* In-built LED Pin 13: This pin is connected with an built-in LED, when pin 13 is HIGH – LED is on and when pin 13 is LOW, its off. Along with 14 
  Digital pins, there are 6 analog input pins, each of which provide 10 bits of resolution, i.e. 1024 different values. They measure from 0 to 5 volts 
  but this limit can be increased by using AREF pin with analog Reference() function.
* Analog pin 4 (SDA) and pin 5 (SCA) also used for TWI communication using Wire library. Arduino Uno has a couple of other pins as explained below:
* AREF: Used to provide reference voltage for analog inputs with analogReference() function.
* Reset Pin: Making this pin LOW, resets the microcontroller.
# Arduino Uno to ATmega328 Pin Mapping
![Arduino Uno to ATmega328 Pin Mapping](https://camo.githubusercontent.com/f4bc4f1ac9ebec04c90566faccaa0bc38a2ade063fa3933fab9052313ea242ae/68747470733a2f2f692e696d6775722e636f6d2f5434795558594a2e706e67)
# Software
Arduino IDE (Integrated Development Environment) is required to program the Arduino Uno board.([Download it here](https://arduino.cc/en/Main/Software)).
# Programming Arduino
![Programming Arduino](// the setup function runs once when you press reset or power the board void setup() {   // initialize digital pin LED_BUILTIN as an output.   pinMode(LED_BUILTIN, OUTPUT); }  // the loop function runs over and over again forever void loop() {   digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)   delay(1000);                       // wait for a second   digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW   delay(1000);                       // wait for a second })
