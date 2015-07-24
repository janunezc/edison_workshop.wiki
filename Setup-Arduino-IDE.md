Install ARDUINO IDE.

1. Open Windows File Manager on the following Workshop SD Card Location:  

   `edison_workshop/installers/03_arduino_ide/`

1. Install 7Zip by executing the `7z920-x64.msi` file following defaults:

   `edison_workshop/installers/03_arduino_ide/7z920-x64.msi`

1. Right-click on the `Arduino15.7z` file and select 7-Zip > Extract Files from the contextual menu.
   
   * Using the '...' ellipsis button of the 'Extract to' field, navigate to the following path

   `C:\Users\{{username}}\AppData\Roaming` where {{username}} is the name of your windows account.

   * This will create a folder with predefined settings named Arduino15 under `C:\Users\{{username}}\AppData\Roaming`

1. Right-click on the ZIP File named `arduino-1.6.5-r2-windows.zip` and select `7-Zip > Extract Files` from the contextual menu.

   * Extract to C:\
   * This will create a folder named `C:\arduino-1.6.5-r2` from which you can run ARDUINO IDE


1. Go to Tools > Board: ??? > Boards Manager

1. Search for "Intel Edison" and Install the board definition

1. Restart Arduino IDE