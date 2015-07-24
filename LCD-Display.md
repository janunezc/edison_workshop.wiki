[[Home]] | [[Blink]] | [[POT]]

## Description
In this exercise you will program the Edison Board and make all connections needed to display data in an LCD Display (LCD=Liquid Crystal Display)

You will also learn some ways to change the background color of an LCD RGB Display

#### HATS: `Happy Programmer`, `Daring Electronics`

## Steps for LCD Display Basic Exercise "Hello World"

1. Assembly the Intel Edison Board with the Seeed Grove Starter Kit Interface Shield

1. Connect the RGB LCD Display to one of the I2C Ports in the Groove Shield

1. Install LCD Library on ARDUINO IDE
   1. Locate the `$(edison_workshop)/libraries/Grove_LCD_RGB_Backlight` folder and copy it (the folder) into the `c:\program files\arduino\libraries` folder.

1. Open ARDUINO IDE (after libraries are properly copied in previous step)

1. In ARDUINO IDE Open the LCD Hello World sketch located in $(edison_workshop)/ex_02_lcd/HelloWorld/HelloWorld.ino

1. Compile and send the sketch to the Intel Edison Board by clicking on the "Right Arrow" button in the tool bar or by using the menu Sketch > Upload (Ctrl+U)

1. Notice the LCD shows "Hello Maker" and the color codes as they vary. Background color in the LCD varies consequently.

##(!) CHALLENGE
Modify the sketch so that it begins with blue instead of red.

