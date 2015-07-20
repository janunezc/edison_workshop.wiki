Steps for Basic BLINK Experiment

1. Open ARDUINO IDE and Configure it for Intel Edison on the proper PORT

1. Open File > Examples > 01.Basics > Blink

1. Modify the setup() method so that it looks like this:

`C++

void setup() {`
  `// initialize digital pin 13 as an output.`
  `Serial.begin(9600); //Initiates Serial Port Monitor at 9600 bauds`
  `Serial.println("BLINK SETUP"); //Sends "Blink Setup" to Serial Port Monitor`
  `pinMode(13, OUTPUT);`
`}`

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

1. Open the Serial Monitor by clicking on the Magnifying glass in the toolbar far right, or by hitting 