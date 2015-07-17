## Description
This procedure flashes the latest LINUX image on the Edison Board

## Steps:

### STEP 1: Delete all files in the Edison Drive

### STEP 2: Copy latest image files into the Edison Drive
This workshop has been tested with `edison-image-ww18-15.zip` version of the Edison Image.

You need to download it, unpack it to the root folder of your Edison drive.

[download](https://dl.dropboxusercontent.com/u/33003688/edison_workshop_files/installers/02_image_flashing/edison-image-ww18-15.zip)

### STEP 3: Execute the flashing and reboot 
Using putty execute this command in the LINUX environment of the Edison board.

`reboot ota`