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

## Modes description

By pressing the "Mode" button, the controller allows to do several things described below.

### Display current temperature

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode0.jpg)

By default, the LCD display 3 temperatures in real time: 
* At the right of the first row: the thermostat temperature (°C), it corresponds to the required temperature indoor
* At the left of the second row: the indoor temperature (°C)
* At the right of the second row: the outdoor temperature (°C)

Several options are available by pressing "+" and "-" buttons:

**Pressing "+" or "-"** allows to navigate to Minimum and Maximum temperatures displays (i.e. the minimum indoor and outdoor, and the maximum indoor and outdoor temperature met since the plug of the controller).

**Pressing "+" and "-"** allows to reset the Minimum ans Maximum temperatures.

### Display mean temperature statistics

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode1.jpg)

The mean indoor and outdoor temperatures are calculated using a given storing time step. This mode displays these temperatures for the 50 last time steps elapsed. Each time step is displayed automatically but "+" and "-" buttons can also be used to navigate between time steps.

### Display fan statistics

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode2.jpg)

As for the mean temperature statistics, this mode displays the number of start of the fan and the running time for each time step.

### Set thermostat

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode3.jpg)

This mode allows to set the wished indoor temperature. Use the "+" and "-" buttons for moving it with a 0.5°C step.

### Set the minimum temperature deviation to run the fan

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode4.jpg)

Use the "+" and "-" buttons for moving it with a 0.5°C step.

### Set fan temporisation

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode5.jpg)

Use the "+" and "-" buttons to define the minimum waiting time between fan start/stop. The minimum time is 30 seconds and there is no limitation for maximum.

Pressing simultaneously "+" and "-" buttons will cause a manual start or stop of the fan (depending the state of this one).

### Set LCD timeout

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode6.jpg)

Define the time of the LCD to automatically switch off. The minimum time is 30 seconds and there is no limitation for maximum.

### Set storage time step

![Bread Board](https://github.com/DDorch/ThermoControl_DDorch/blob/master/wiki/lcd_mode7.jpg)

Define the time step used for storing the mean temperatures and the fan statistics. The minimum time is 30 seconds and there is no limitation for maximum.