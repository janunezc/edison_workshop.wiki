[[Home]] | [[pvCloud]]

## Description
In this exercise, we will connect a sensor of your choice and send its data to your pvCloud app.

### HATS
* The Gurú in `Edison`, `Electronics`, `pvCloud`, `Web Communications`
* `Extrovert`, `Outgoing` or `Collaborative` `Genius` (if such thing existed)
* You are here because of a transcendental reason.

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

1. Send the program to the Edison Board and determine if it is working properly.
   * Use the Docs & Drivers tab, "Technical Details" section, Example #3, Second Link, to determine if values are arriving to pvCloud. You can add a `&optional_last_limit=10` parameter to the end of the URL to get just a subset of the values.

1. CHALLENGE: Modify the loop() function to read the sensor of your choice, and send the value to pvCloud if it changes beyond a trigger of 20. If you chose a binary type of sensor (push button for instance) then the trigger requirement is not applicable, you just send the value to pvCloud when value changes.

* use this call to send the actual numeric value:

> `pvCloud.SendFloat("SENSOR_NEW_VALUE", sensorValue);`

* You can find an example for the POT Sensor in the sketch located here:

> `edison_workshop\ex_08_pvCloud_Sensors\sensors_pvcoud_POT`