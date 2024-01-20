
## Creating a bootable image of WindowsXP
Install a desktop version of qemu (2.11/2.12) and go through the process of installing windowsxp to a qemu raw disk image file- img. Archive.org is a good place to look for some windowsxp install CD-ROM iso files.

Create an disk image to install to in the shell
qemu-img create -f raw winxp.img 10G

Use Qemu Desktop to boot qemu from the windowsxp install CD-ROM iso image using this configuration file as a script and run it-
`qemu-system-x86_64 -localtime -cpu coreduo -m 512 -accel tcg -hda winxp.img -cdrom winxp_iso_name.iso -boot d -enable-kvm -device cirrus-vga,vgamem_mb=8 -net nic,model=rtl8139 -net user`

This will create a disk image with WindowsXP installed, In the next steps you can transfer the files to your Quest Headset and boot them.

## APK and support files install on Quest headset
* You'll need to combine the split zip TestPassthroughx86. Use adb to install it. There is also a qemuwinxp.conf file. Please use it (its for booting on the Quest)
* You should transfer your disk image into the files folder of the apk (/sdcard/Android/data/com.AnjinGames.PassthroughTestx86/files/)
* You will also need to transfer the rom files from the simonsroms.zip into files folder of the apk

efi-e1000.rom  efi-rtl8139.rom  efi-virtio.rom 
bios-256k.bin  kvmvapic.bin  vgabios-cirrus.bin  vgabios-stdvga.bin

* Copy the qemuwinxp.conf file to the files folder of the apk.

It has the following config:
`qemu-system-x86_64 -localtime -cpu coreduo -m 512 -accel tcg -hda /sdcard/Android/data/com.AnjinGames.PassthroughTestx86/files/winxp.img -device cirrus-vga,vgamem_mb=8 -net nic,model=rtl8139 -net user`         

Run the app from inside the Quest :
Library - Applications- set the first filter menu to Unknown sources 
run PassthroughTestx86                                                                     

Troubleshooting: It won't boot and crashes or has a blank screen. 
* use adb logcat | grep qemu to see any errors. Best to look at the start when you first run the app.
