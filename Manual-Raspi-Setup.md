## What?
If you do not want to use the official image for whatever reason, or just interested in how this all works, see below for rough ingredients on what to do to get to a working system.

Note that it is **much** simpler to use the readymade image instead!

### Caveat 
This definitely is not a 100% step-by-step guide that you can just follow blindly. I probably did not add all steps I used, and some steps might differ a bit for you. If you get stuck, don't give up, but try again, google your probelm, poke around, or ask othr people. This is all basic boot-strapping stuff in the linux world.

### How to
First of all, make sure to run Raspberry Pi OS 10 "Buster", not the more recent version 11 "Bullseye". Why? While Buster is not the most recent version, it is the one that works with the Raspi HQ cam without a ton of changes that would still need to be made (They changed the entire API in Version 11, and the Python bindings are still in beta, and completely different, too)

- download _Raspberry Pi Imager_ from the [Raspberry Pi Website](https://www.raspberrypi.com/software/) and start it
- Under "Operating System, make sure to pick the "Raspberry Pi OS Lite (Legacy)", called "Buster", also known as version 10. The short description is _"A port of Debian Buster with security updates and no desktop-environemnt"_. 
- Under "Storage", select the microSD card you inserted into your card reader.
- Before clicking "Write", click the gear icon in bottom right:
  - Do not allow to copy the wiki password from keychain. We won't use Wifi, it is just too slow for the amount of data the scanner produces (about 30 MB/s while it is running)
  - Set the hostname to `filmkorn-scanner.local`. We kinda depend on this hostname.
- Now write the image. When done, insert the microSD card into your Raspi (without powering it up yet)
- Connect the Raspi to your local Network via wired Ethernet. If you don't have wired Ethernet, connect it to your Mac's Ethernet Jack, and enable "Internet Sharing" under "System Settings -> General -> Sharing" to share your Mac's Wifi with computers connected to its Ethernet port (Click on the little "i" to configure it like this). 
- Connect the Raspi HQ Cam as described in its manual. 

Also, connect a monitor and a keyboard to the Raspi to finish the setup. Now give the Raspi power and see it power up. This might cause a few reboots and take a while, eventually you will a sunset picture and be asked to finish the setup: 
  - Set Country/Language/Timezone as needed
  - Change the default password `raspberry` to something else that you can remember. You should diable password ssh later once your keys are deployed
  - When prompted to select a Wifi, skip
  - Update the Software packages as suggested, you might get critical security fixes here. This will not update to the (unwanted) "Bullseye" version though, so you are safe here.
- When the wizard has finished, allow the potential reboot.
- After the reboot, use `sudo raspi-config`, go to the `Interfaces` section and enable at least `Camera`, `SSH` and `I2C` and reboot once more.
- Due to some obscure bug, the keyboard locale is sometimes set wrong after setup. If you cannot write `-` or `/`or `ä` etc properly in the Raspi's Terminal, use the "Localizations" section in `raspi-config` to re-configure your keyboard layout (probably "Apple ANSI", if you used your Mac's keyboard for setup)
- Make sure that you have ssh keys deployed that allowed password-less access from your Mac to your Raspi and vice versa. See Wiki for details, or see what the `pair.sh` script from this repo does.
- You can disconnect the Monitor, Keyboard, Mouse and get back to your Mac once you got bidirectional auth working.
Make sure to `sudo apt-get install` the following packages on your Raspi:
- `python3` 3.7.3 or newer
- `python3-smbus` to make python talk I<sup>2</sup>C (`sudo apt-get install python3-smbus`)
- `python3-picamera` for support of the Raspi HQ Camera (`sudo apt-get install python3-picamera`)
- `lsyncd`: `sudo apt-get install lsyncd`
- type `mkdir ~/raw-intermediates` to have a destination for our scanned raw image data (not readable yet by common software, hence "intermediates")
- `git clone https://github.com/fwachsmuth/Filmkorn-Raw-Scanner.git` in ~ to get the latest bits on our Raspi.

- Add `su pi -c 'lsyncd /home/pi/Filmkorn-Raw-Scanner/raspi/lsyncd.conf'` to `/etc/rc.local`
- Add `tmpfs /mnt/ramdisk tmpfs nodev,nosuid,size=1G 0 0` to /etc/fstab, `mount -a` or reboot

- `sudo rpi-update 0642816ed05d31fb37fc8fbbba9e1774b475113f` worked to downgrade to Kernel 5.4.79-v7l+ — newer ones do not set EXIF field `As Shot Neutral 1 1 1` properly (or, more detailed, `strings jpeg+raw.jpg | grep gain` returns `...gain_r=1.000 gain_b=1.000...` where these should be floats > 1.

- `sudo usermod -a -G video pi` to allow pi video output w/o sudo
- `sudo apt-get install fim`

- add `dtoverlay=disable-wifi` and `dtoverlay=disable-bt` to `/boot/config.txt`

```
tmpfs /mnt/ramdisk tmpfs nodev,nosuid,size=1G 0 0
tmpfs /tmp tmpfs defaults,noatime,nodiratime,size=32M 0 0
tmpfs /var/tmp tmpfs defaults,noatime,nodiratime,size=128M 0 0
tmpfs /var/log tmpfs defaults,noatime,nodiratime,size=32M 0 0
```

`/opt/vc/bin/tvservice -o; /opt/vc/bin/tvservice -p` to `/etc/rc.local` to clear screen (doesn't work as needed)