Anjin Virtual Computer is a very lean system which will halt when the qemu conf file isn't setup properly.

Your first step to finding the problem is to use 

**add logcat | grep libqemu**

this will pull out the qemu messages and give you an idea if your disk image is being found or you have some missing roms.

Your disk images/roms need to go in the apps home folder which will be located in

** \/sdcard/Android/data/com.AnjinGames.Passthrough720/files **

(Passthrough720 may need to be changed to the version of AVC your are running, check the installed apk location)

The easiest way to create and test a qemu system is to use a PC/Mac to create the system using a standard version of Qemu then transfer the disk image and roms to the emulator.

the ParamConfigObject.txt should contain your qemu config file name ie qemuvirtsmp.conf and should be created using adb shell **command echo -n "qemuvirtsmp.conf" >ParamConfigObject.txt**

if you still have problems with the disk paths add the full path from the root of the file system ie /sdcard/Android/data...etc