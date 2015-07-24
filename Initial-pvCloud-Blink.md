[[Home]] | [[My First pvCloud Interactions]]

## Description
This experiment implements a normal BLINK example and adds one line of code to notify pvCloud of each BLINK iteration.

## Pre-requisites
1.  You should have already done [[My First pvCloud Interactions]] so that your Edison is already connected to a pvCloud App.

## Steps
1. Open ARDUINO IDE

1. In the menu, open the BLINK example (menu > File > Examples > 01.Basics > Blink

1. Send the sketch (program) to the Edison Board. And verify it properly blinks.

1. Modify the sketch by adding this line to the beginning of the loop() function
<pre>
system("node ~/pvcloud_api.js action='add_value' value='BLINK' value_type='TEXT' value_label='BLINK_TEST' captured_datetime='2000-01-01+00:00'");
</pre>

1. Send the modified sketch to the Edison Board and verify it properly blinks.

1. In pvCloud verify that the latest value changes with each blink iteration.
* Go to Your App in pvCloud > Docs & Drivers Tab > Technical Details section > Example #3 > 2nd Link (no optional parameters)

## Challenge
Try to determine how fast (how frequently) you can send data to pvCloud for your network conditions.
