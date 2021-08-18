# Anjin Virtual Computer

18 Aug 2021

## Installation
As this is an experimental release you will need to put your Quest into developer mode. See Quest website for how to do this.

install the AnjinVirtualComputer apk on the Quest:
`adb install AnjinVirtualComputer apk`

`unzip the hda.img.zip file (creates hda.img)`

`zip -d hda.img.zip `(or whatever your OS does to unzip files)

using adb push command push these files from the repo into the /sdcard/Android/data/com.AnjinGames.VRLinuxG4AndroidHostTest/files/ folder.
kernel-vexpress
vexpress.dtb
hda.img

ie: `adb push kernel-vexpress /sdcard/Android/data/com.AnjinGames.VRLinuxG4AndroidHostTest/files/kernel-vexpress`

The kernel comes from here- https://github.com/vfdev-5/qemu-rpi2-vexpress
The Hard disk image is Raspbianlite Stretch from the RPi website

## Logging in

Wait for boot to finish (3-4 minutes)

You will use the hands keyboard for the shell. Make sure the space has good even lighting, not too dark and not too bright. If you are having problems resort to using a pointing finger for each hand. It may help just to use a single hand. Backspace can be used to erase any mistakes.

 at the login username prompt type `pi `(then enter)
then type the password- `raspberry`  (then enter)

Well done! after a few seconds you will get the shell prompt and be able to type commands.

### Further install issues:

Your DNS is may not be set correctly
inside the Anjin Virtual Computer in the shell- change /etc/resolvconf.conf where there is a line #nameserver 127.0.0.1 to your external ISP nameserver (You may have to reboot afterwards)

## Desktop
type `startx` to run xwindows. Its slow to start (2 minutes) but once started it runs fairly quickly. 
Mouse
the air mouse is like a touch pad above the three coloured buttons. wave you hand around in the space above the buttons and the cursor will move. Its like a joystick. The three coloured buttons are red for select, blue for menu and red for task switch (alt-tab also task switches)

To maximise a window Alt-m (useful in default 640x480 mode)

The menu has three main apps xterm a linux command shell, netsurf internet browser and viking a GPS mapping app. Select each app but moving the mouse cursor and pressing red select button.

## Higher resolutions (experimental feature)

use` fbset -xres 1024 -yres 768 -depth 32` in the shell before running startx
but there is a catch. The screen won't work correctly and you must type startx even if it looks bad :-). Then it will be fine.

800x600 and 320x200 are also supported. 

What else can I do?

Lots... You can install most debian packages. apt install <packagename> is the command for this.

Probably best if you look at the RaspberryPi or Debian documentation for other questions :-)
