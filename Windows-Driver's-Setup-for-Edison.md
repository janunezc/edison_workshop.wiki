[[Home]] | [[Setup Arduino IDE]]

## Description: 
This procedure shows how to setup Intel Edison drivers and the actual board to program it from your laptop.

#### HATs: `Windows Administration Geek` 

## Steps:

### Step 1: Assembly the board
1. Connect the power supply

1. Connect the two USB Cables to the Laptop

### Step 2: Install FTDI Driver 
This allows serial communication to the linux environment in the Edison.
Run this program **as administrator** to install the FTDI driver

`edison_workshop\installers\01_drivers`\\**`CDM v2.12.00 WHQL Certified.exe`**

### Step 3: Install Edison Driver
This allows to program it from ARDUINO IDE and to access Disk Drive
Run this program **as administrator** to install the EDISON COM USB Ports driver

`edison_workshop\installers\01_drivers`\\**`IntelEdisonDriverSetup1.2.1.exe`**

### Step 4: Verifications
1. Open Windows Device Manager

1. Verify the following ports are now available. If not present, reboot your computer and verify again.
   * Network Adapters
      * `Intel Edison USB RNDIS Device ##` _**(!) You may need to disable this device (right-click > disable) if it conflicts with your WIFI Connection.**_
   * Ports (COM & LPT)
      * `Intel Edison Composite Device (COM##)`
      * `Intel Edison Virtual Com Port `**`(COM##)`** _**(!) Take note of the COM Port assigned. This will be used to connect ARDUINO IDE to the Edison**_
      * `USB Serial Port `**`(COM##)`**  _**(!) Take note of the COM Port assigned. This will be used to access LINUX Terminal using puTTY**_

### Step 4: Known Issues and final checks
* Edison Ethernet Driver may conflict with your actual WIFI Connection in your laptop. If that happen you'll need to disable RNDIS device driver in Windows Device Manager

* If ports are not showing up in the Device Manager, you may need to reboot the whole thing by
  1. Power off the Edison board by unplugging all connectors
  1. Power it back on and connect it back to your computer
  1. Reboot your computer