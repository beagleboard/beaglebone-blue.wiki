1. Depending on the image (use BBBL not BBB images!) one may need to edit the file `/boot/uEnv.txt` on the SD card in order for the SD card contents to be flashed onto the firmware eMMC. (Otherwise it will simply boot the SD image.)
Thus uncomment the line containing `init-eMMC-flasher-v<number>.sh` either manually or using this command:
`sed -i 's_#\(cmdline=init=/opt/scripts/tools/eMMC/init-eMMC-flasher-v[0-9]+.sh\)_\1_' /path/to/emmcblkX/mount/boot/uEnv.txt` where `X` usually is `0` depending on how many SD card slots are available on the host.

1. Eject the sdcard from your computer.
1. Put it into your BeagleBoneBlue.
1. Hold the update button labeled `SD` (the one by itself).
1. Restart (RST button) or power up (while still pushing SD button).

This tells the board to boot off the sdcard, with the instruction to
flash the sdcard onto the boards firmware (this is the default option for some `BBBL-blank` images).

Flashing can take some minutes.

## How to tell if it is flashing?

At first a blue heartbeat is shown indicating the image is booted. On flash procedure start the blue user LEDs light up in a cylon pattern (back and forth).

When finished either all blue LEDs are on or the board is already switched off.

If the LEDs are on for a long time then it may indicate failure, e.g. if wrong image. Easy to detect if a reboot not succeeds, i.e. board turns off again while booting or shortly thereafter (depending on what incompatible image was flashed).