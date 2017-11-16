flash firmware
Depending on the image (use BBBL not BBB images!) one may need to edit a file in the `boot` directory in order for the sdcard to be flashed onto the firmware emmc. Otherwise it will simply boot the SD image.

    sed -i 's_#\(cmdline=init=/opt/scripts/tools/eMMC/init-eMMC-flasher-v[0-9]+.sh\)_\1_' /boot/uEnv.txt

Eject the sdcard from your computer.
Put it into your BeagleBoneBlue.
Hold the update button labeled `SD` (the one by itself).
Restart (RST button) or power up (while still pushing SD button).

This tells the board to boot off the sdcard, with the instruction to
flash the sdcard onto the boards firmware (this is the default option for some `BBBL-blank` images).

Flashing takes a couple of minutes. At first a blue heartbeat is shown, then once flashing starts the blue user LEDs flash in a cylon (back and forth) pattern.
When finished either all blue LEDs are on or the board is already switched off.
If the LEDs are on for a long time then it may indicate failure, e.g. if wrong image. Easy to detect if a reboot not succeeds, i.e. board turns off again while booting or shortly thereafter (depending on what incompatible image was flashed).