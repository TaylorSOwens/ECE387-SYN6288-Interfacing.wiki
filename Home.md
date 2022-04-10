Welcome to the ECE387-SYN6288-Interfacing wiki!

# Project Overview
In this project, I take a SYN6288 Speech Synthesis Module and implement it to spell out my name, "Taylor", as well as spell out the class, "ECE 387". This chip utilizes UART communication to send data packet commands which instruct the chip to play the inputted phrase. This chip in particular is a Chinese Speech Chip which can pronounce Chinese words, and spell out English words, hence the spelling the of Taylor and ECE387, rather than pronouncing them.

![Pictured: SYN6288 Speech Synthesis Module](https://m.media-amazon.com/images/I/61nkJPmXIEL._AC_SX679_.jpg)

## Components
* ATmega328p
* SYN6288 Speech Synthesis Module

## Wiring Guide

| Arduino | SYN6288 |
|---------|---------|
| 5V      | VDD     |
| RX      | TX      |
| TX      | RX      |
| GND     | GND     |

## Programming
I utilized a community library, [Syn6288](https://github.com/brucetsao/LIB_for_MCU/tree/master/Arduino_Lib/libraries/Syn6288), to build send play commands to the SYN6288 chip to have it synthesis text sent audibly. The code creates variables, representing the words I would like spelled in hex. These are then sent using the the play command from the library which takes the text to synthesize, the length of the text, and the background music to play as parameters. The library then creates a data packet with this information to send to the chip over the serial pins.

## Demo
Linked below is a video of my demo of the project functioning as intended:

[Youtube Video](https://youtu.be/XtoSSYjBWrc)

## Problems and Issues
* The primary problem I had with this project was that I was only able to purchase a Chinese Speech Synthesis Module. This created the problem of difficult testing because I was unable to test pronunciation due to my inability to speak/understand Chinese. This cornered my project in to only being examples of spelling rather than the full functionality of the chip. This also caused an issue with my chip related to spelling ECE387 where it would spell ECE in English and then count the numbers in Chinese due to the chip only having numbers stored in Chinese.

* The other problem I have faced relates to the programming of the chip in AVR. In order to program the chip, I needed to use an existing library that translated commands in to data packets. This library was designed for the Arduino IDE which contains the other libraries needed for the SYN6288 library to function. This made it difficult to implement in C and AVR which I was unable to do. It appears that a potential fix would be to manually include all of the libraries referenced recursively by the Arduino.h library which was not included in AVR itself.


