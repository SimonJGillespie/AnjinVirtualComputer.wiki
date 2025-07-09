Find the PasthroughMax20 files- combine them to make a zip and rename as an apk then sideload onto Quest3 (not tested on other versions)

Bluetooth mouse needs you to put your hand behind the keyboard (do it to one side to avoid pressing keys) its a hack, don't do this right away as the OS's seem to crash- wait until there is a pointer on the screen

-usb -device usb-tablet is needed in the qemu conf file for both haiku and winxp. This gives absolute coordinates and is a good thing TM.
both windowsxp and haiku autodetect this and work great.

This version autodetects the library used due to the qemu-system-x86_64 or emu-system-aarch64 at the start of the qemu conf file.

Param file is used to switch between qemu conf files.

All paths must be full path ie /sdcard/Android/data/com.AnjinGames.PassthroughTestx86/files/winxp.img

For support go mastodon: @simongillespie@mastodon.gamedev.place or X: anjin_games

touchscreen support: left hand touch is RMB press, right hand touch is LMB. Left and Right pinching also does the same. Pointer moves by hovering hand over the screen. For finer control hover and use the pinch interface

If you get into a situation where windowsxp is crashing when changing resolution after starting up in a 16bit screen. Delete the cirrus driver and let it reinstall again.