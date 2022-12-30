## What?
If you do not want to use the official image for whatever reason, or just interested in how this all works, see below for rough ingredients on what to do to get to a working system.

Note that it is **much** simpler to use the readymade image instead!

### Caveat 
This definitely is not a 100% step-by-step guide that you can just follow blindly. I probably did not add all steps I used, and some steps might differ a bit for you. If you get stuck, don't give up, but try again, google your probelm, poke around, or ask othr people. This is all basic boot-strapping stuff in the linux world.

### Task List

#### Auth Setup / Pairing
- Before doing actual stuff on the Raspberry Pi, you need to create "key pairs" to maintain security. This might feel all very cryptic (it is!), but it is important to stick to it: Your scanner will sit on your network, so we absolutely do not want it to be a possible backdoor for intruders. The key-pair approach avoids weak things like passwords and assures that strictly only your Mac is able to control your Raspi via the network. [Here](https://docs.typo3.org/m/typo3/guide-contributionworkflow/main/en-us/Appendix/OSX/SSHKeyOSX.html) is one of a bazillion good tutorials. If you don't dare reading, jsut do the following:
  - Open Terminal.app on your Mac
  - Type (or copy) `ssh-keygen -t ed25519`. (FYI: ed25519 is just the most moern and secure key type, not a passord or so)
  - Press `Enter` to accept the proposed name and storage location
  - Press `Enter` again to not set a passphrase. You can also set a passphrase, but it makes things a tad more complicated — you'll need to read for that. If you don't hand out your private key to others (and you should really never ever do that, ever), you can live without a passphrase.
  - Once you see the "randomart image", you are done.
- Now download _Raspberry Pi Imager_ from the [Raspberry Pi Website](https://www.raspberrypi.com/software/) and start it
- Under "Operating System, make sure to pick the "Raspberry Pi OS Lite (Legacy)", called "Buster", also known as version 10. The short description is _"A port of Debian Buster with security updates and no desktop-environemnt"_. You do *not* want "Bullseye" (Version 11). While Buster is not the most recent version, it is the one that works with the Raspi HQ cam without a ton of changes that still need to be made (They changed the entire API in Version 11, and the Python bindings are still in beta, and completely different)
- Under "Storage", select the microSD card you inserted into your card reader.
- In the Mac Terminal.app, type `pbcopy < ~/.ssh/id_ed25519.pub` and hit Return. This copys the public key (which is a just text file) to your clipboard.
- Before clicking "Write", click the gear icon in bottom right:
  - Do not allow to copy the wiki password from keychain. We won't use Wifi, it is just too slow for the amount of data the scanner produces (about 30 MB/s while it is running)
  - Set the hostname to `filmkorn-scanner.local` (You can totally use a different hostname than `filmkorn-scanner`, but this manual might not work without changes then)
  - Allow "Use password authentication" under "Enable SSH"
  - Set the "locale settings" to a keyboard style of your liking
- Now write the image. When done, insert the microSD card into your Raspi (without powering it up yet)
- Connect the Raspi to your lcoal Network via wired Ethernet. If you don't have wired Ethernet, connect it to your Mac's Ethernet Jack, and enable "Internet Sharing" under "System Settings -> General -> Sharing" to share your Mac's Wifi with computers connected to its Ethernet port (Click on the little "i" to configure it like this). 
- Connect the Raspi HQ Cam as described in its manual. Also, connect a monitor and a keyboard to the Raspi to finish the setup. Now give the Raspi power and see it power up. This might cause a few reboots and take a while, eventually you will a sunset picture and be asked to finish the setup: 
  - Set Country/Language/Timezone as needed
  - No need to change the default passowrd `raspberry`, since we won't allow password access from remote — so feel free to skip this step
  - When prompted to select a Wifi, skip
  - Update the Software packages as suggested, you might get critical security fixes here. This will not update to the (unwanted) "Bullseye" version though, so you are safe here.
- When the wizard has finished, allow the potential reboot.
- After the reboot, select the Raspberry Pi symbol in the start menu, click `Preferences` and select `Raspberry Pi Configuration`:
  - Go to the `Interfaces` tab and click enable at least `Camera`, `SSH` and `I2C` and reboot once more.

  - Due to some obscure bug, the keyboard locale is sometimes set wrong after setup. If you cannot write `-` or `/`or `ä` etc properly in the Raspi's Terminal, use the "Localizations" tab to re-configure your keyboard layout (propably "Apple ANSI", if you used your Mac's keyboard for setup)
-  Just in case anything went wrong, you can start the wizard again via `sudo piwiz` in the Raspi Terminal
- You can now disconnect the Monitor, Keyboard, Mouse and get back to your Mac.
- In your Mac Terminal, type `ssh pi@filmkorn-scanner.local`. You should be greated with a few lines of text and see `pi@filmkorn-scanner2:~ $ ` as the last line. You just successfully and securely connected to your Raspi from your Mac! Note that no other computer can connect to your Raspi, unless you manually give it your private key (just don't).
- ??? `python3` (latest should be fine, I'm using 3.10.9 right now) — no, it's 3.7.3 on the Raspi
- ??? `python3-smbus` to make python talk I<sup>2</sup>C `sudo apt-get install python3-smbus` 
- ??? `python3-picamera` for support of the Raspi HQ Camera `sudo apt-get install python3-picamera` 
- `lsyncd`: `sudo apt-get install lsyncd`
- `mkdir ~/raw-intermediates`
- `sudo nano /etc/ssh/sshd_config` to `PubkeyAuthentication yes`
- Host * / StrictHostKeyChecking no to /etc/ssh_config


- `git clone https://github.com/fwachsmuth/Filmkorn-Raw-Scanner.git`
- To allow the Raspi (only) to send files securely to the Mac, we need another key pair. In theory you could reuse the keys already created earlier, but since the scope of "allow configuring the film scanner" and "allow full access to my Mac" are very different scopes, we better maintain separate key-pairs. To do this,
  - use Terminal.app on yor Mac, while it is connected to your Raspi. You can easily see this by the `pi@piscan:~ $` prompt in the terminal.
  - type `ssh-keygen -t ed25519 -f .ssh/id_piscan_ed25519` and hit <Enter> thrice. This will create a secure key pair on the Raspberry Pi.
  - For the next command, you need to know your Mac's Ethernet-Wire IP Address. To find it out,
    - open System Settings App
    - click on *Network*
    - Select the Interface that represents your wired Ethernet. It is *not* called "Wi-Fi", and it hsould have a green dot next to it. The name could be sometning like "USB 10/100/1000 LAN" or something totally different.
    - Now click on Details..." and then on "TCP/IP". Note down the IP-Adress (e.g. `192.168.178.42` or `192.168.2.1` or so)
    OR
    - `sudo apt-get install arp-scan`
    - `sudo arp-scan -l`
    ...but it's hard to see which one the Mac is. Plus, on the Mac, it needs an interface.
    OR
    - `sudo apt-get install avahi-utils`
    - `avahi-browse -at`
  - `whoami`on Mac
  - Enable Remote Login on Mac
  - `ssh-copy-id -i .ssh/id_piscan_ed25519.pub peaceman@192.168.2.1`
- Display Drivers: `git clone https://github.com/goodtft/LCD-show.git`, `sudo ./MPI5001-show` # Don't messes up too many things

