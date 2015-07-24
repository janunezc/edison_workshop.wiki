[[Home]] | [[Login and Setup a pvCloudApp]]

##pvCloud BLINK Exercise
This consists of modifying BLINK sketch to send data to pvCloud.

##Pre-requisites:
1. You should have already executed [[LCD Display]], [[POT]] and [[Servo Motor]] and [[Ultrasonic Proximity]] exercises

##Steps:
1. Login to <a href="https://costaricamakers.com/pvcloud" target="_blank">pvCloud<a> using your workshop-provided Generic Account and Password. pvCloud will display a list of Apps named "Intel ##"

1. Go to the app corresponding to your Workshop Kit

1. Go to the "Docs&Drivers Tab" and expand the "The easy way with ARDUINO and NODEJS"

1. Look for the Step 1 of 3 and copy the "wget" command string to the clipboard

1. Execute the wget command in the Linux console of Edison with Putty. This will download the pvCloud driver to your Edison and connect it to your pvCloud App.

1. Run the following command in the Linux console of your Edison in Putty

<pre>
node ~/pvcloud_api.js action='add_value' value='TEST' value_type='TEXT' value_label='WORKSHOP' captured_datetime='2000-01-01+00:00'
</pre>

##(!) CHALLENGE
TBD
