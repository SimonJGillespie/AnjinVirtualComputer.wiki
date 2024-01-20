# Experimental Quest Passthrough Version of AnjinVirtualComputer for XRLinux.

You will need to have dev access turned on in the headset

use zip to combine the two split files- Testpass.zip and Testpass.z01. Unzip to get the apk and use adb to install the APK.

below is the config file which must be placed in the files folder in /sdcard/Android/data/com.AnjinGames.PassthroughTest/files/
on your quest headset.

`qemu-system-aarch64 -cpu cortex-a53 -M virt -m 720 -drive if=virtio,file=/sdcard/Android/data/com.AnjinGames.PassthroughTest/files/deb10small.img -kernel /sdcard/Android/data/com.AnjinGames.PassthroughTest/files/vmlinuz104 -initrd /sdcard/Android/data/com.AnjinGames.PassthroughTest/files/initrd104.gz -netdev user,id=eth0 -device virtio-net-device,netdev=eth0 -device nec-usb-xhci -device usb-kbd -device usb-tablet -usb -device virtio-gpu-pci -show-cursor -redir tcp:2020::22  -append root=/dev/vda1#rw#anything#other`

The initrd104.gz and vmlinuz104 files are from Debian 10. I suggest you use a desktop version of qemu to create the disk image deb10small.img. This is can be done with the netiso install image from the Debian site.



If you meed help tweet a message to @anjin_games on X/twitter