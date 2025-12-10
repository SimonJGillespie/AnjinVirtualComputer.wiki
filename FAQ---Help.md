### Install Process

The current version of the system uses the apk files in the releases section. Choose the right one for your headset

install the apk using: **adb install [filename]**

Your disk images/roms need to go in the apps home folder which will be located in

**\/sdcard/Android/data/com.AnjinGames.Passthrough720/files**

a qemu.conf file will be needed in the same folder 

(Passthrough720 may need to be changed to the version of AVC your are running, check the installed apk location)

the ParamConfigObject.txt should contain your qemu config file name ie qemuvirtsmp.conf and should be created using adb shell **command echo -n "qemuvirtsmp.conf" >ParamConfigObject.txt**

### Getting the Error messages

**adb logcat | grep libqemu**

Anjin Virtual Computer is a very lean system which will halt when the qemu conf file isn't setup properly.

this will pull out the qemu messages and give you an idea if your disk image is being found or you have some missing roms.

The easiest way to create and test a qemu system is to use a PC/Mac to create the system using a standard version of Qemu then transfer the disk image and roms to the emulator. Get it right there first.

if you still have problems with the disk paths add the full path from the root of the file system ie /sdcard/Android/data...etc

If you need more help contact anjin3413 on Discord or @anjin_games on X.