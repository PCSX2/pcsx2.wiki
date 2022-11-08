## What is a GS dump?
A GS dump is an export of instructions sent from the PS2 core to the "Graphics Synthesizer" (aka "GS"). The instructions can be replayed in PCSX2, and even on a real PS2, to quickly reproduce, inspect, and resolve graphics errors. This allows helpers to figure out what's wrong with a game, and developers to fix the emulator.

## For wxWidgets Builds:
Use the key combination `Shift + F8`

## For Qt Builds:
`Debug` > `Save Single Frame GS Dump`


## Where does the GS dump save to?
GS dumps are saved to the /snaps folder.
- If you used the PCSX2 installer, you will find it in `Documents/PCSX2`.
- If you are using a nightly build, you will find it next to the PCSX2 executable.
- If you are using Linux and QT, the default directory is `$HOME/.config/PCSX2/`

----
**Your graphics settings DO NOT affect the dump, and you will not need to change renderers, hardware fixes or any other settings.**

More information is available on the [PCSX2 forums](https://forums.pcsx2.net/Thread-How-to-create-a-proper-GS-dump)