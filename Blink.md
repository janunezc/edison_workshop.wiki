[[Home]] | [[Setup Arduino IDE]] | [[LCD Display]]

## Description
This will be our first program sent to the Edison board from the ARDUINO IDE.

#### HATs: `Daring Programmer`, `Electronics Nubbie`, `Yes.. Daring Programmer`

## Steps for Basic BLINK Experiment

1. Open ARDUINO IDE and Configure it for Intel Edison on the proper PORT

1. Open File > Examples > 01.Basics > Blink

1. Notice the sketch has two main functions: setup() and loop(). Setup function runs once when the sketch is executed; loop is executed "eternally" every time it finishes it gets called again.

1. Compile and send the sketch to the Intel Edison Board by clicking on the "Right Arrow" button in the tool bar or by using the menu Sketch > Upload (Ctrl+U). Wait for the "Transfer Complete" message on ARDUINO IDE's terminal. Once the sketch is uploaded, the "13 pin" LED will blink.

1. Modify the setup() method so that it looks like this:
<pre>
    // the setup function runs once when you press reset or power the board
    void setup() {
  
      Serial.begin(9600); //initialize Serial Port
      Serial.println("BLINK SETUP"); //Sends "BLINK SETUP" to serial port
      pinMode(13, OUTPUT); // initialize digital pin 13 as an output.
    }
</pre>

1. Modify the loop() function so that it looks like this:
<pre>
    // the loop function runs over and over again forever
    void loop() {
      Serial.println("TURNING BLINK LED ON");
      digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)
      delay(1000);              // wait for a second
      
      Serial.println("TURNING BLINK LED OFF");
      digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW
      delay(1000);              // wait for a second
    }
</pre>

1. Compile and send the sketch to the Intel Edison Board by clicking on the "Right Arrow" button in the tool bar or by using the menu Sketch > Upload (Ctrl+U)

1. Open the Serial Monitor by clicking on the Magnifying glass in the toolbar far right, or by hitting [CTRL + SHIFT + M] 

1. Notice the new messages coming to the Serial Monitor when LED is turned on and off.

## (!) Challenge
Modify the sketch so that it blinks every half of a seconds.

## More Info
You can find the final working file of this exercise here:

`edison_workshop/master/ex_01_blink/blink_end/blink_end.ino`