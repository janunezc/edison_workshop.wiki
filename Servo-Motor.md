[[Home]] | [[POT]] | [[Ultrasonic Proximity]]

## Description

This consists of controlling a servo motor based on the readings from a knob POT sensor and displayed in the LCD Display.

### HATS: 
* `Proud Electronics Guru (I get POT)` 
* `Happy Programmer (even in C++)`

##Pre-requisites:
1. You should have already executed [[LCD Display]] and [[POT]] exercises

##Steps:
1. Connect the POT Sensor to the A0 port in the Groove Interface.

1. Connect the SERVO MOTOR to the D6 port in the Groove Interface.

1. Open ARDUINO IDE 

1. In ARDUINO IDE Open the POT sketch located in $(edison_workshop)/ex_04_servo/POTToServo/POTToServo.ino

1. Compile and send the sketch to the Intel Edison Board by clicking on the "Right Arrow" button in the tool bar or by using the menu Sketch > Upload (Ctrl+U)

1. Notice the LCD shows "Hi!. I'm SERVO" and the background color stays on light blue.

1. Also notice POT VALUE:### is shown in the second row of the display.

##(!) CHALLENGE
Let's make LCD Display show the angle instead of the POT value.
Also, lets explore if your SERVO supports the whole 0-179 degree range.