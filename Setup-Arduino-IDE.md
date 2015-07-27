[[Home]] | [[Windows Driver's Setup for Edison]] | [[Blink]]

## Description
In this part, we'll install and configure ARDUINO IDE in your computer to program an Intel Edison board.

#### HATs: `Windows Administration Geek`

## Install ARDUINO IDE.

1. Open Windows File Manager on the following Workshop SD Card Location:  

   `edison_workshop/installers/03_arduino_ide/`

1. Install 7Zip by executing the `7z920-x64.msi` file following defaults:

   `edison_workshop/installers/03_arduino_ide/7z920-x64.msi`

1. Right-click on the `Arduino15.7z` file and select 7-Zip > Extract Files from the contextual menu.
   
   * Using the '...' ellipsis button of the 'Extract to' field, navigate to the following path

   `C:\Users\{{username}}\AppData\Roaming` _where **{{username}}** is the name of your windows account._

   * This will create a folder with predefined settings named Arduino15 under `C:\Users\{{username}}\AppData\Roaming`

1. Right-click on the ZIP File named `arduino-1.6.5-r2-windows.zip` and select `7-Zip > Extract Files` from the contextual menu.

   * Extract to C:\
   * This will create a folder named `C:\arduino-1.6.5-r2` from which you can run ARDUINO IDE

## Setting up ARDUINO IDE for Intel Edison
1. Open the ARDUINO IDE by running the arduino.exe file located at `C:\arduino-1.6.5-r2`

1. In the Menu, go to `Tools > Board:{{some board name}} > Intel Edison` (at the very bottom of the list)

1. Also in the Menu, verify the option now reads `Tools > Board: Intel Edison`

1. In the menu, select the port for your edison at `Tools > Port`