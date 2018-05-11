# Welcome to the ZxR0 wiki!
## What is ZxR0?
It will be an RPi0 based expansion for any ZX Spectrum **16K/48K, 128K/+2, +2A/+3, +2B, +3B** and hopefully most of the clones that have a compatible edge connector.

## Motivation:
 - RPi0 is incredibly affordable small yet pretty powerful computer. The [HW](https://www.raspberrypi.org/blog/zero-wh) version is ~11€.
 - use your ZX as a terminal for RPi0 (something like a ssh/telnet client). This means you will be able to easily configure (e.g. setup wifi) and control the connected RPi0 from ZX.
 - get access to internet (if you have the WiFi version).
 - load any games/apps in seconds. These games/apps can be loaded from your local collection but also directly from internet.
 - use any controllers (e.g. an USB keyboard, or gamepads) supported by RPi0 as a replacement for Kempston/Sinclair/Cursor joysticks but also for QAOP or any other keyboard combinations.
 - get access to **Z80 ASM/C compilers** ([SDCC](http://sdcc.sourceforge.net/) & [Z88DK](https://www.z88dk.org)) on RPi0.
 - compile your favorite apps directly on RPi0, but load them on your Spectrum. You can even create and compile your own ROM replacement.
 - debug your apps (on RPi0 using an emulator).
 - basically, we can use RPi0 to offload any heavy work but still enjoy it from your Spectrum.
 - so, overall, it will make your ZX pretty smarter.

### What is **NOT** ZxR0?
Is not an emulator! RPi0 will have an emulator, but that will be use only for debugging. 

## Goals:
 - Free as in freedom: GPLv3 HW design and SW. The user will have **FULL** access to HW specs, but also to all the software stack (for ZX, RPi0, but also for the proxy chip (CPLDs, MCUs or whatever will will choose to use for that job)). Anyone can study, change and improve any of these (HW and SW) components.
 - **KISS** (Keep It Simple Stupid), no unnecessary SW or HW components e.g. no RAM/ROMS chips as long as on RPi0 we have tons of memory.
 - **KICS** (Keep It Cheap Stupid), the components (does NOT include RPi0 and its SDCard) to build the board should not cost more than 20€!
 - Small form factor. Because I expect only the proxy chip and the Rpi0 female header (in which we'll stick the rpi0) are the biggest components, I think the board will be quite small.
 - **Optionally** a nice case.

[Milestone 1](https://github.com/bog-dan-ro/ZxR0/milestone/1) tracks all the mandatory hardware goals & research for this project.

[Milestone 2](https://github.com/bog-dan-ro/ZxR0/milestone/2) tracks all the mandatory software goals & research for this project.
