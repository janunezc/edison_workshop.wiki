# Description: 
This procedure shows how to setup Intel Edison drivers and the actual board to program it from your laptop.

# Steps:

##Step 1: Assembly the board
1. Connect the power supply

1. Connect the two USB Cables to the Laptop

## Step 2: Install FTDI Driver 
This allows serial communication to the linux environment in the Edison.
Run this program **as administrator** to install the FTDI driver

`edison_workshop\installers\01_drivers`\\`CDM v2.12.00 WHQL Certified.exe`

[download](https://dl.dropboxusercontent.com/u/33003688/edison_workshop_files/installers/01_drivers/CDM%20v2.12.00%20WHQL%20Certified.exe)

## Step 3: Install Edison Driver
This allows to program it from ARDUINO IDE and to access Disk Drive
Run this program **as administrator** to install the EDISON COM USB Ports driver

`IntelEdisonDriverSetup1.2.1.exe`

[download](https://dl.dropboxusercontent.com/u/33003688/edison_workshop_files/installers/01_drivers/IntelEdisonDriverSetup1.2.1.exe)

## Step 4: Known Issues and final checks
* Edison Ethernet Driver may conflict with your actual WIFI Connection in your laptop. If that happen you'll need to disable RNDIS device driver in Windows Device Manager

* Verify Ports