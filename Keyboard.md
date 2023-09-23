# Keyboard

## Connecting a Keyboard to the Aquarius<sup>+</sup>
Currently, only USB keyboards connected to the USB port of the Aquarius<sup>+</sup> are supported. At this time, wireless keyboards are not supported, although the Bluetooth feature will be an option explored later by the development team.

Please not that USB hubs are not supported. As such, keyboards with a built-in USB HUB will not work (such as most wired Apple USB keyboards).

You can also use keyboards that include a USB wireless receiver such as a Logitech MK235 Mouse+Keyboard combination. This has the additional benefit of being able to use the mouse in the future, once this feature is implemented.

## Keyboard Shortcuts

| Key combo        | Description                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------ |
| `ESC`            | Equivalent of pressing CTRL-C, for example used to stop a BASIC program                          |
| `CTRL+ESC`       | Reset the Aquarius<sup>+</sup> (Z80 bus reset)                                                   |
| `CTRL+SHIFT+ESC` | Reset the ESP32 + FPGA + Z80, somewhat equivalent to turning the system off and on again         |
| `ScrollLock`     | When scroll lock (LED) is on, the cursor keys and F1-F6 will function as a hand controller connected to port 1. |
| `NumLock`        | When num lock (LED) is on, the numbers of the keypad will type numbers on your Aquarius<sup>+</sup>. |
| `PrintScreen`    | Take screenshot (text mode only). Saved as `screenshot01.scr`. Filename will increment every time the key is pressed, but will revert to 1 when the ESP32 is rebooted.|
| `GUI+F12`        | Dump the contents of a cartridge connected to the cartridge port to a file called `dumpfile.rom` |

The `GUI` key is the same as the Windows logo key on most PC keyboards or the Apple icon on Mac keyboards.

## Verified Compatible Keyboards ##
| Connection           | Make & Model                                    | Verified by                |
| -------------------- | ----------------------------------------------- | -------------------------- |
| Wired                | DELL Keyboard, KB216t                           | Kaylor                     |
| Wired                | DELL Keyboard, RT7D50                           | Templeman                  |
| Wired                | ViewSonic KeyMate KBM-KU-306 VSACC27936-2M      | Harrington                 |
| Wired                | Kinesis Advantage 2                             | Konrath                    |
| Wired                | CHERRY Stream Keyboard TKL Wired                | Konrath                    |
| Wireless, USB Dongle | Logitech K400+ Wireless Keyboard with Touchpad  | Kaylor                     |
| Wireless, USB Dongle | Logitech MK235 Wireless Keyboard & Mouse        | van den Hoef               |
| Wireless, USB Dongle | XBox s/x Keyboard (no ESC or modifier keys)     | Harrington                 |

