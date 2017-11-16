1. (optional, already enabled by default for some `BBBL-*` images) On the SD card edit the file `/boot/uEnv.txt` in order for the SD card contents to be flashed onto the firmware eMMC. (Otherwise the BBBL will do no more than boot the SD image.)
Uncomment the line containing `init-eMMC-flasher-v<number>.sh` either manually or using these commands substituting `X` with what your SD card shows in `/dev/`:
    * `sudo mount /dev/emmcblkXp1 /mnt`
    * `cd /mnt`
    * `sed -i 's_#[ ]*\(cmdline=init=/opt/scripts/tools/eMMC/init-eMMC-flasher-v[0-9]+.sh\)_\1_' boot/uEnv.txt` 

1. Eject the sdcard from your computer.
1. Put it into your BeagleBoneBlue.
1. Hold the update button labeled `SD` (the one by itself) to boot off the sdcard.
1. Restart (RST button) or power up (while still pushing SD button).

Flashing can take some minutes.

## How to tell if it is flashing?

At first a blue heartbeat is shown indicating the image is booted. On flash procedure start the blue user LEDs light up in a cylon pattern (back and forth).

When finished either all blue LEDs are on or the board is already switched off.

If the LEDs are on for a long time then it may indicate failure, e.g. if wrong image. Easy to detect if a reboot not succeeds, i.e. board turns off again while booting or shortly thereafter (depending on what incompatible image was flashed).