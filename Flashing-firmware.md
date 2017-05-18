flash firmware
You have probably plugged your board in, and gone to the boards webserver but you want to use something more hands on! 1. Update the firmware to the latest and greatest instructions [here](http://192.168.7.2/bone101/Support/BoneScript/updates/) One thing the instructions don't mention is that you need to edit a file in the boot directory in order for the sdcard to be flashed onto the firmware.

    edit /boot/uEnv on the sdcard.
    Change
    ##enable Generic eMMC Flasher:
    ##make sure, these tools are installed: dosfstools rsync
    #cmdline=init=/opt/scripts/tools/eMMC/init-eMMC-flasher-v3.sh
    to
    ##enable Generic eMMC Flasher:
    ##make sure, these tools are installed: dosfstools rsync
    cmdline=init=/opt/scripts/tools/eMMC/init-eMMC-flasher-v3.sh
    Eject the sdcard from you computer and put it in your Beagle Blue Bone
    Hold the update button (the one by itself) along with the reset, 
        then let go of the reset, 
        and then the upgrade. 
   This tells the board to boot off the sdcard, with your instruction to
   flash the sdcard onto the boards firmware.

The flashing only takes a couple of minutes. 