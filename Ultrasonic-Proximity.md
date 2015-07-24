[[Home]] | [[Servo Motor]] | [[pvCloud]]

##Description

This consists of controlling a servo motor based on the readings from a knob POT sensor and displayed in the LCD Display.

#### HATS:
* `Annoyed Electronics Again` (just at the beginning)
* `Proud Electronics Guru Again` (with some bit of doubt)
* `Scared Programmer` (its C++)

##Pre-requisites:
1. You should have already executed [[LCD Display]], [[POT]] and [[Servo Motor]] exercises

##Steps:
1. Connect the Ultrasonic Proximity Sensor HC-SR04 to the GND, 13, 12, 11 Ports in the Edison Groove Interface.

1. Open ARDUINO IDE 

1. In ARDUINO IDE Open the POT sketch located in $(edison_workshop)/ex_05_ultrasonic/ProxToServo/ProxToServo.ino

1. Compile and send the sketch to the Intel Edison Board by clicking on the "Right Arrow" button in the tool bar or by using the menu Sketch > Upload (Ctrl+U)

1. Notice the LCD shows "Hi!. I'm PROXIMI" and the background color becomes under control of POT connected to A0, ranging between extreme red to extreme blue.

1. Also notice DISTANCE:### cm is shown in the second row of the display.

1. Also the SERVO motor angle is controlled by the distance detected by the Ultrasonic Sensor when it is below 20 centimeters.

##(!) CHALLENGE
Let's make Ultrasonic Distance sensor readings more stable.
