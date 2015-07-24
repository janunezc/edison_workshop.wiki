[[Home]] | [[Login and Setup a pvCloudApp]]

##pvCloud BLINK Exercise
This consists of sending commands and data to pvCloud via Linux terminal and via Browser calls.

##Pre-requisites:
1. You should have already executed [[LCD Display]], [[POT]] and [[Servo Motor]] and [[Ultrasonic Proximity]] exercises

##Steps:
1. Login to <a href="https://costaricamakers.com/pvcloud" target="_blank">pvCloud<a> using your workshop-provided Generic Account and Password. pvCloud will display a list of Apps named "Intel ##"

1. Go to the app corresponding to your Workshop Kit

1. Go to the "Docs&Drivers Tab", collapse the "introduction" section and expand the "The easy way with ARDUINO and NODEJS"

1. Look for the Step 1 of 3 and copy the "wget" command string to the clipboard

1. Execute the wget command in the Linux console of Edison with Putty. This will download the pvCloud driver to your Edison and connect it to your pvCloud App.

1. Run the following command in the Linux console of your Edison in Putty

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

