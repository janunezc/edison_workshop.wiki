[[Home]] | [[Login and Setup a pvCloudApp]]

### **(!) This procedure has to be already performed in EDISONS for the workshop.**

##Description
This consists of sending commands and data to pvCloud via Linux terminal and via Browser calls.

#### HATS
* `Programmer` pre-Guru
* `Linux` Genius
* `Web Communications` Rockstar
* Just a very `daring person`

##Pre-requisites:
1. You should have already executed [[LCD Display]], [[POT]] and [[Servo Motor]] and [[Ultrasonic Proximity]] exercises

##Steps:
1. Login to <a href="https://costaricamakers.com/pvcloud" target="_blank">pvCloud<a> using your workshop-provided Generic Account and Password. pvCloud will display a list of Apps named "Intel ##"

1. Go to the app corresponding to your Workshop Kit. (Labeled in the Edison Box)

1. Go to the "Docs&Drivers Tab", collapse the "introduction" section and expand the "The easy way with ARDUINO and NODEJS"

1. Look for the Step 1 of 3 and copy the "wget" command string to the clipboard. This command instructs LINUX to download pvCloud connector driver into your Edison Board.

1. Open puTTY Serial Terminal (`edison_workshop\installers\putty.exe`)

1. Connect your puTTY terminal to the COM PORT assigned to your Edison "USB Serial Port (COM##)" in Device Manager use 115200 as the port speed.
   * Hit Enter key in your laptop to get it talking to LINUX in the Edison Board
   * Login using 'root' user.

1. Execute the **wget** command in the Linux console of Edison with Putty. This will download the pvCloud driver to your Edison and connect it to your pvCloud App.
   * TO DO THIS, JUST RIGHT-CLICK ON THE TERMINAL WINDOW JUST AFTER COPYING THE WGET COMMAND TO THE CLIPBOARD.

1. Run the following command in the Linux console of your Edison in Putty. Use Copy/Paste: Copy from the line below and Paste (right click) in the terminal.
<pre>
node ~/pvcloud_api.js action='add_value' value='TEST' value_type='TEXT' value_label='WORKSHOP' captured_datetime='2000-01-01+00:00'
</pre>
   * notice it returns some JSON code with the data that was sent to the database.
1. Run the following command in the linux console to get the latest record sent to pvCloud for this app
<pre>
node ~/pvcloud_api.js action='get_last_value' value_label=''
</pre>
   * notice this returns some JSON code with the data of the last entry sent to pvCloud for this app.
1. In pvCloud web site, in the "Docs & Drivers" tab, collapse the "ARDUINO & NodeJS" section and expand the "Technical Details" section

1. Look for example #2 - "Get the last value" and click on the 2nd link of the example (no optional parameters one)

   * This will open a new browser tab and displays last record stored in pvcloud for this app.
