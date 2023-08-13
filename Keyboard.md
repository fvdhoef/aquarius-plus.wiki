# Keyboard

## Connecting a keyboard to the Aquarius+
Currently, only keyboards that can be connected to the USB port of the Aquarius+ are supported.

Please not that USB HUBs are not supported and as such, keyboards with a built-in USB HUB will not work (such as most wired Apple USB keyboards).

You can also use keyboards that include a USB wireless receiver such as a Logitech MK235 Mouse+Keyboard combination. This has the additional benefit of being able to use the mouse in the future, once this feature is implemented.

## Keyboard shortcuts

| Key combo        | Description                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------ |
| `ESC`            | Equivalent of pressing CTRL-C, for example used to stop a BASIC program                          |
| `CTRL-ESC`       | Reset the Aquarius+ (Z80 bus reset)                                                              |
| `CTRL-SHIFT-ESC` | Reset the ESP32 + FPGA + Z80, somewhat equivalent to turning the system off and on again         |
| `ScrollLock`     | When scroll lock (LED) is on, the cursor keys and F1-F6 will function as a hand controller connected to port 1. |
| `NumLock`        | When num lock (LED) is on, the numbers of the keypad will type numbers on your Aquarius. |
| `PrintScreen`    | Take screenshot (text mode only). Saved as `screenshot01.scr`. Filename will increment every time the key is pressed, but will revert to 1 when the ESP32 is rebooted.|
| `GUI-F12`        | Dump the contents of a cartridge connected to the cartridge port to a file called `dumpfile.rom` |

The `GUI` key is the same as the Windows logo key on most PC keyboards or the Apple icon on Mac keyboards.
