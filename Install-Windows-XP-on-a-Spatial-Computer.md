## x86 Qemu experimental version

Creating a bootable image of WindowsXP
* I suggest you install a desktop version of qemu and go through the process of installing windowsxp to a qemu raw disk image file- img. Archive.org is a good place to look for some windowsxp files.
https://computernewb.com/wiki/QEMU/Guests/Windows_XP

APK install
* You'll need to combine the split zip TestPassthroughx86. Use adb to install it. There is also a qemuwinxp.conf file. Please use it (its for booting on the Quest)
* You should transfer your disk image into the files folder like above
* You will also need to transfer the rom files from the romsbins.zip into the Quest app folder.

efi-e1000.rom  efi-rtl8139.rom  efi-virtio.rom 
bios-256k.bin  kvmvapic.bin  vgabios-cirrus.bin  vgabios-stdvga.bin

The rom files depend on the qemu display options/network drivers but thats what I have in my install.

Troubleshooting: It won't boot and crashes or has a blank screen. 
* use adb logcat | grep qemu to see any errors. Best to look at the start when you first run the app.
* leave some spaces at the end of the config file. There is a bug to do with the config line, I'm working on it ;-)

Please send me a tweet if you need support. You can also log a ticket here but let me know on Twitter as I don't monitor this site.
