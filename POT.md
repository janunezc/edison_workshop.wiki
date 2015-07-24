[[Home]] | [[LCD Display]] | [[Servo Motor]]

## Description

This consists of a knob sensor known as POT or "variable resistor" being connected to the Edison and read and displayed in the LCD Display.

#### HATS: `LCD Expert` `Annoyed Electronics (how come POT??)`

## Pre-requisites:
1. You should have already executed [[LCD Display]]

## Steps:
1. Connect the POT Sensor to the A0 port in the Grooove Interface.

1. Open ARDUINO IDE 

1. In ARDUINO IDE Open the POT sketch located in $(edison_workshop)/ex_03_pot/POTToLCD/POTToLCD.ino

1. Compile and send the sketch to the Intel Edison Board by clicking on the "Right Arrow" button in the tool bar or by using the menu Sketch > Upload (Ctrl+U)

1. Notice the LCD shows "Hi!. I'm POT" and the background color stays on light blue.

1. Also notice POT VALUE:### is shown in the second row of the display.

##(!) CHALLENGE
POT is somehow unstable as the system reads +/- 1 unit of difference from the POT Sensor. Modify the sketch so that works less unstable.
