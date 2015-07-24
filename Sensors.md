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

1. Create a new sketch (File > New) and make it look like this:

<pre>

#include "pvcloud_lib.h"

void setup() {
  pvCloud.SendString("SKETCH MONITOR","SETUP BEGINS");
  pvCloud.LogEntry("setup() begin");
  // put your setup code here, to run once:

  previousValueTest();



  pvCloud.SendString("SKETCH MONITOR","SETUP COMPLETE");
  pvCloud.LogEntry("setup() end");
}

void loop() {
  // put your main code here, to run repeatedly:

}

int previousValue = -1;
bool valueHasChanged(int value, int trigger){
    if(abs(value-previousValue)>=trigger || previousValue == -1){
      previousValue = value;
      return true;
    }
    else {
      return false;
    }
}


void previousValueTest(){
  int fakeTrigger = 5;
  int fakeValue = 100;
  if(valueHasChanged(fakeValue,fakeTrigger)){
    pvCloud.SendString("SKETCH MONITOR","previousValueTest() Successfully detected first value change");
  }

  fakeValue = 102;
  if( ! valueHasChanged(fakeValue,fakeTrigger)){
    pvCloud.SendString("SKETCH MONITOR","previousValueTest() Successfully detected small value as no big deal");
  }

  fakeValue = 110;
  if( ! valueHasChanged(fakeValue,fakeTrigger)){
    pvCloud.SendString("SKETCH MONITOR","previousValueTest() Successfully detected important value change");
  }  
}

</pre>

1. Modify the sketch to read your sensor, verify if sensor value has changed since last reading, and if it has changed, submit the value to pvCloud using the following instruction from the library:

<pre>


</pre>
