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

## Demo
Linked below is a video of my demo of the project functioning as intended:

[Youtube Video](https://youtu.be/XtoSSYjBWrc)


