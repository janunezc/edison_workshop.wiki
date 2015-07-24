[[Home]] 

## Description
In this exercise, we will connect a sensor of your choice and send its data to your pvCloud app.

### HATS
* Edison Expert
* pvCloud Expert
* Sensors Expert

## Steps
1. Choose one of the sensors you have already used in this workshop (POT, Ultrasonic) or anyone you feel confortable to begin exploring.

1. Copy the pvcloud_arduino_library folder (`edison_workshop\libraries\pvcloud_arduino_library`) to your Arduino IDE libraries instance (`C:\arduino-1.6.5-r2\libraries`)

1. Using the ARDUINO IDE, open the base exercise program located in the following path:`edison_workshop\ex_08_pvCloud_Sensors\sensors_pvcoud_base\sensors_pvcoud_base.ino`

1. Read the code, discuss it with your peer and instructor if necessary to understand its main features:

   * Setup Function: 

      1. It reports to pvCloud that the function started, it also logs in a local log file in Linux that the function started. 

      1. It does a BLINK routine to let the user know that the program is starting.

      1. It performs a "Previous Value Test" fakes a change on a value that should meet a predefined trigger to be considered an important change.

      1. It reports to pvCloud a to the local log file that the Setup() function finished.

   * The valueHasChanged() function: It determines if a value has changed in compared with a "previous value" and an specified trigger.

   * The previousValueTest() function: It just tests that the logic in valueHasChanged really works.

   * The blinkSignal() function: It blinks 5 times.


