16 Dec 2026: World Labs: Atlas API Texture and Vertex Color Splat2Mesh modes tested and working using Astra 6.3 and Neon to configure and run API using tool calling. Recommended 1.5m to 300k targetFaces

7 Dec 2026: Galaxy XR headset tested with working Agentic + VR Holodeck support. First 4K headset!!

6 Dec 2026: Voice controlled Agent + Holodeck Support worked for the first time with support for all major AI models and local models on a Quest3. Look for a release here in a week or 2 for GXR and Quest3. A VisionPro release will be on the Tinyemu based projects. Full source code for GXR and Quest3 projects will finally be released.

2 Nov 2026: Uboot modified to work with Tiny Emulator on VisionOS. Debian 13/Trixie Kernel boots for the first time. This will allow a greater Linux distro selection. Debian 13 boots and works great (including Desktop)

29 Oct 2026: Anjin Virtual Computer uses should know this but just in case- if you're not using gpu acceleration  you can use a snapshot with a qcow2 disk to instantly boot up from the snapshot. To save enable telnet and savevm vm in the monitor use -loadvm vm. We will automate this soon.

29 Jun 2026: Ubuntu 22.04 + ROS2 install tested and working

28 Jun 2026: Arch Linux 2026 Qemu Image tested and working
[Arch 2026 Qemu image](https://ftp.jaist.ac.jp/pub/Linux/ArchLinux/images/latest/)

30 Mar 2026: Blender runs accelerated with the GPU for the first time.

12 Mar 2026: AI: Nanobot framework support added with tool calling used to build first vibe coded program in-world

24 Feb 2026: New release: New release dropped for Quest3 with passthrough camera and Bonzini bug fix for x86_64 ssl errors

20 Feb 2026: AI: OpenClaw support added: runs for the first time in XR on the Quest3. QuestClaw has hatched

18 Feb 2026: AI: Quest real-world passthrough camera works allowing Pose tracking, Hand tracking, Object detection and FaceMesh with real life things. And of course you are running it all under Linux with GPU acceleration.

15 Feb 2026: AI: Mediapipe realtime object detection works, input from a Unity camera and output to a Unity texture in-world.

13 Feb 2026: AI: Mediapipe Object Detection runs for the first time with a Unity (Game Engine) sourced image

7 Feb 2026: AI: Mediapipe Facemesh and Pose tracking tested and working as gpu accelerated apps.

6 Feb 2026: AI: Mediapipe hand tracking gpu demo processes a video correctly for the first time on a Quest3 under Linux in Anjin Virtual Computer. (Mediapipe v0.10.14) built using bazel and GPU option.

2 Feb 2026: AI: tensorflow lite object recognition demo (label_image) runs in x86_64 mode with GPU acceleration (its been running for some time on Arm64)- use the -cpu with an option that supports avx2 like -cpu max.

29 Jan 2026: Work begins on gen2 AI projects- tflite and Mediapipe evaluation. Experiment with zero copy imaging from in-world sources.

25 Jan 2026: Debian 12 Bookworm tested successfully for AVC (align with ROS2 and possible Ubuntu use)

Dec 2025: Galaxy XR headset version of Anjin Virtual Computer released

23 Oct 2025 : World first- XR stereoscopic rendering in Unity app providing the first phase of XR in XR capabilities.
[XR in XR video (Youtube)](https://youtube.com/shorts/HujE6NkwKB4)

21 Oct 2025 : VR games run accelerated for the first time using Unity3D
https://studio.youtube.com/video/ZePr8Q8ZUeo/edit

20 Oct 2025 : Unity3D games run accelerated for the first time

9 Oct 2025 : x86_64 plugin GPU acceleration working for the first time.

8 Oct 2025 : Fullscreen capability for Godot Games

7 Oct 2025 : Bluetooth Gamepad support for playstation controllers

Quake2 running on AVC
[Youtube Video](https://www.youtube.com/results?search_query=anjin+virtual+computer)

New ! Bluetooth keyboard support: Samsers Foldable Bluetooth is recommended by JohnD.

New ! Bring your games to Virtual Godot Engine on Anjin Virtual Computer- Download the goldfish plugins and use URT.

# Welcome to Anjin Virtual Computer: Run Linux or WindowsXP on Quest3
![Quake2 on Quest3](https://pbs.twimg.com/media/Gv6A3LgXYAEdan7?format=jpg&name=4096x4096)
Quake2
 
![Godot Engine Games](https://pbs.twimg.com/media/GxasfcPXcAE0rR2?format=jpg&name=4096x4096)
Kenney Plaformer3D demo using the Godot Game Engine

Anjin Virtual Computer enables you to run Operating Systems such as WindowsXP or Linux on your Quest. 

Its main features are
* Mixed Reality and Virtual Reality versions
* Graphical support for desktops including experimental 3D acceleration
* Networking support
* Virtual keyboard and mouse
* Based on Qemu so VMs can be moved from Desktop Qemu to the Quest
* AR Version has transparency control and multiple monitor modes- Standard, Desktop Curve and Cinema Curve.

## Getting started


To get started with installing. Select the OS you want to install

[Raspbian  Virtual Reality (Easy, lots of hand holding)](https://github.com/SimonJGillespie/AnjinVirtualComputer/wiki/An-easy-install:-Raspbian-Linux)

[Windows XP Mixed Reality](https://github.com/SimonJGillespie/AnjinVirtualComputer/wiki/Install-Windows-XP-Mixed-Reality)

[Debian 10 Arm64 Linux Mixed Reality](https://github.com/SimonJGillespie/AnjinVirtualComputer/wiki/Install-Arm64-Linux-Mixed-Reality)


## Get to know your Anjin Virtual Computer
[What can Anjin Virtual Computer do? ](https://github.com/SimonJGillespie/AnjinVirtualComputer/wiki/What-can-Anjin-Virtual-Computer-do)


