# Welcome to the Droid2600 wiki!

## Introduction

Droid2600 is a Atari 2600 VCS emulator running on Android devices.

Special support for TV devices such as the Amazon TV Stick has been built in, including great integration for remote controls. Additionally, support for gamepads is a key feature - as classic gaming is't great fun on touch screens. 

## Download Droid2600 APK

- [Droid64 v1.0.0](https://github.com/rosc77/Droid64/releases/download/1.0.0/org.codewiz.droid2600-1.0.0.apk)

## Placing ROM files

Droid64 scans the following directories for ROM files / cartridges:

- Download
- Download/droid2600
- Download/stella
- Documents
- Documents/droid2600
- Documents/stella

In addition, every directory is scanned for archive files "droid2600.zip" and "stella.zip" allowing to easily deploy a whole package of disks, tapes and snapshots to a device.

In case you want to quickly start downloaded games from your device without further preparation, enable the "scan ZIP files" option. If enabled, all ZIP files (not only droid2600.zip and stella.zip) will be scanned for ROMs.

## Using touch screen

Using a touch input (on smartphones and tablets) allows a multitude of things:

- left side is used as the virtual stick
- right side is used as the virtual fire button
- upper right corner is used to open the ROM selector
- bottom right corner is used to popup the menu
- upper left corner is used to trigger Console Reset
- upper middle area is used to trigger Console Select

## Using a gamepad

Button usage

- Button A: Fire
- Button L1: Console Reset
- Button R1: Console Select
- Button Start: Open ROM selector
- Button Select or Button Menu: Opening the menu
- Button Thumb-Right: Toggle zoom modes

Special buttons (such as those on a Amazon Fire TV Stick remote control)

- Button Pause: Toggle pause
- Button Fast-Forward: Enable warp mode
- Button Rewind: Disable warp mode

## Settings

Besides the straight forward options, there are some interesting things:

- Warp mode: Run emulation as fast as possible.
- Swap joystick: swap joystick to be used for the emulated port 1 (if swapping is enabled) or port 2 (default)

## Implementation Note

Droid2600 is based on the brilliant Stella multi-platform Atari 2600 VCS emulator.
Stella was originally developed for Linux by Bradford W. Mott, and is currently
maintained by Stephen Anthony. Thanks to the Stella team for the fantastic work!

--

Have fun!

Roland

PS. Contribution is welcome!
