You will need to have developer access turned on in the headset and be able to use ADB.

## Creating a bootable image of Debian 10.4 with virtio drivers

* Install a desktop version of qemu using a package manager in Linux or go to the [Qemu install page](https://www.qemu.org/download/#source)

* Download a Debian 10.4 install CDROM iso file from the Debian website (A netiso install is easiest)

* Create an disk image (using the shell)
`qemu-img create -f raw deb10small.img 10G`

* Use Qemu Desktop to boot qemu from the debian10 install CD-ROM iso image:
Save this config as a script and run it-
`qemu-system-aarch64 -cpu cortex-a53 -M virt -m 720 -drive file=/big/qemu/[Your CD-ROM filename].iso,index=2,media=cdrom -drive if=virtio,file=/sdcard/Android/data/com.AnjinGames.PassthroughTest/files/deb10small.img -kernel /sdcard/Android/data/com.AnjinGames.PassthroughTest/files/vmlinuz104 -initrd /sdcard/Android/data/com.AnjinGames.PassthroughTest/files/initrd104.gz -netdev user,id=eth0 -device virtio-net-device,netdev=eth0 -device nec-usb-xhci -device usb-kbd -device usb-tablet -usb -device virtio-gpu-pci -show-cursor -redir tcp:2020::22  -append root=/dev/vda1#rw#anything#other`

* You can use the default answers to complete the install. This will create a disk image with WindowsXP installed, 

In the next steps you will transfer the files to your Quest Headset and boot them.

## APK and support files install on Quest headset
* You will need to have developer access turned on in the headset and be able to use ADB. See Meta Quest website for details.
Look in the Code Repository for the files needed for these steps-
* You'll need to combine the split zip files- Testpass.zip and Testpass.z01. Unzip the combined file to get the apk and use adb to install the APK.
* Transfer your disk image into the files folder of the apk (/sdcard/Android/data/com.AnjinGames.PassthroughTest/files/)
* Copy the kernel vmlinuz104 and initrd104.gz files into the files folder

* Copy the qemudeb10.conf file to the files folder of the apk.
* Rename it to qemu.conf

It has the following config:
`qemu-system-aarch64 -cpu cortex-a53 -M virt -m 720 -drive if=virtio,file=/sdcard/Android/data/com.AnjinGames.PassthroughTest/files/deb10small.img -kernel /sdcard/Android/data/com.AnjinGames.PassthroughTest/files/vmlinuz104 -initrd /sdcard/Android/data/com.AnjinGames.PassthroughTest/files/initrd104.gz -netdev user,id=eth0 -device virtio-net-device,netdev=eth0 -device nec-usb-xhci -device usb-kbd -device usb-tablet -usb -device virtio-gpu-pci -show-cursor -redir tcp:2020::22  -append root=/dev/vda1#rw#anything#other`


Run the app from inside the Quest :
Library - Applications- set the first filter menu to Unknown sources 
run PassthroughTest                         

## Troubleshooting: It won't boot and crashes or has a blank screen. 
* use adb logcat | grep qemu to see any errors. Best to look at the start when you first run the app.