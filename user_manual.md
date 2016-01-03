# User manual

## Requirements

This project needs the hardware described in the Hardware section and an Arduino IDE versions 1.6.2 or greater.

## Installation

1. [Connect the hardware](hardware) and upload the source code to the Arduino Uno board
1. Put the right sensor outdoor and the left one indoor
1. Connect the fan to the breadboard
1. Plug the arduino board to a 12 V DC power supply

## Description of the buttons

Three buttons allow to interact with the controller. Here the description of these buttons starting from left to right:

1. "Mode" button : Select the function to display and / or set
1. "+" button : select next item in a list or increase a value
1. "-" button : select previous item in a list or decrease a value

## Start up

At Start up, the controller take few seconds to initialise the temperature sensors and read the stored configurations and statistical data in the EEPROM of the Arduino. If you don't want to recover previous configuration and data, keep the "Mode" button pressed during start up.

## Wake up LCD screen

To wake up the LCD display, simply press one of the three buttons.

## Mode description

### Display current temperature

By default, the LCD display 3 temperatures in real time: 
* At the right of the first row: the thermostat temperature (°C), it corresponds to the required temperature indoor
* At the left of the second row: the indoor temperature (°C)
* At the right of the second row: the outdoor temperature (°C)

Several options are available by pressing "+" and "-" buttons:

**Pressing "+" or "-"** allows to navigate to Minimum and Maximum temperatures displays (i.e. the minimum indoor and outdoor, and the maximum indoor and outdoor temperature met since the plug of the controller).

**Pressing "+" and "-"** allows to reset the Minimum ans Maximum temperatures.
