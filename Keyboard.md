# Keyboard

## Connecting a Keyboard to the Aquarius<sup>+</sup>
Currently, only USB keyboards connected to the USB port of the Aquarius<sup>+</sup> are supported. At this time, wireless keyboards are not supported, although the Bluetooth feature will be an option explored later by the development team.

Please not that USB hubs are not currently supported. As such, keyboards with a built-in USB HUB will not work (such as most wired Apple USB keyboards).

You can also use keyboards that include a USB wireless receiver such as a Logitech MK235 Mouse+Keyboard combination. This has the additional benefit of being able to use the mouse.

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
| `CTRL+N`         | Enable the "New" (Latin-1) character set                                                         |
| `CTRL+O`         | Enable the "Old/Original" Aquarius character set                                                 |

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

## Compose Keys
With the introduction of Release V0.18d, the **Aquarius<sup>+</sup>** can support typing extended characters. For the characters to be visible, the user must first enable the Latin-1 character set by typing `CTRL+N` (the Aquarius character set can be re-enabled by typing `CTRL+O`).

For example, to type the copyright © character within a print statement like `PRINT "Copyright © 1982"` a user would have to type the following:
* Type in `PRINT "Copyright ` (note a SPACE after 't' in Copyright).
* Hold down the `LeftAlt` key and press the `o` key and then the `c` key, then release the `LeftAlt` key.
* The © character should appear. If it looks like two pixel blocks, type `CTRL+N` to switch to the extended character set.
* Continue typing ` 1982` followed by the RETURN key (note SPACE before '1982').

| Char | LeftAlt       | | Char | LeftAlt      | | Char | LeftAlt | | Char | LeftAlt |
| ---- | ------------- |-| ---- | ------------ |-| ---- | ------- |-| ---- | ------- |     
|  €   | *=c =C =E*    | |  °   | *oo*         | |  À   | *`A*    | |  à   | *`a*    |
|  ¡   | *!!*          | |  ±   | *+-*         | |  Á   | *'A*    | |  á   | *'a*    |
|  ¢   | *\|c c\| c/ /c* | |  ²   | *^2*         | |  Â   | *^A*    | |  â   | *^a*    |
|  £   | *L- -L*       | |  ³   | *^3*         | |  Ã   | *~A*    | |  ã   | *~a*    |
|  ¤   | *ox xo*       | |  ´   | *''*         | |  Ä   | *"A*    | |  ä   | *"a*    |
|  ¥   | *Y= =Y*       | |  µ   | *mu*         | |  Å   | *oA*    | |  å   | *oa*    |
|  ¦   | *!^*          | |  ¶   | *p! P! PP*   | |  Æ   | *AE*    | |  æ   | *ae*    |
|  §   | *so*          | |  ·   | *..*         | |  Ç   | *,C*    | |  ç   | *,c*    |
|  §   | *os*          | |  ¸   | *,spc spc,*  | |  È   | *`E*    | |  è   | *`e*    |
|  ©   | *oc oC*       | |  ¹   | *^1*         | |  É   | *'E*    | |  é   | *'e*    |
|  ª   | *aa*          | |  º   | *^0*         | |  Ê   | *^E*    | |  ê   | *^e*    |
|  «   | *<<*          | |  »   | *>>*         | |  Ë   | *"E*    | |  ë   | *"e*    |
|  ¬   | *,- -,*       | |  ¼   | *14*         | |  Ì   | *`I*    | |  ì   | *`i*    |
| (-)  | *--*          | |  ½   | *12*         | |  Í   | *'I*    | |  í   | *'i*    |
|  ®   | *or oR Or OR* | |  ¾   | *34*         | |  Î   | *^I*    | |  î   | *^i*    |
|  ¯   | *^-*          | |  ¿   | *??*         | |  Ï   | *"I*    | |  ï   | *"i*    |
|  ×   | *xx*          | |  ÷   | *:- -:*      | |  Ð   | *DH*    | |  ð   | *dh*    |
|      |               | |      |              | |  Ñ   | *~N*    | |  ñ   | *~n*    |
|      |               | |      |              | |  Ò   | *`O*    | |  ò   | *`o*    |
|      |               | |      |              | |  Ó   | *'O*    | |  ó   | *'o*    |
|      |               | |      |              | |  Ô   | *^O*    | |  ô   | *^o*    |
|      |               | |      |              | |  Õ   | *~O*    | |  õ   | *~o     |
|      |               | |      |              | |  Ö   | *"O*    | |  ö   | *"o     |
|      |               | |      |              | |  Ø   | */O*    | |  ø   | */o*    |
|      |               | |      |              | |  Ù   | *`U*    | |  ù   | *`u*    |
|      |               | |      |              | |  Ú   | *'U*    | |  ú   | *'u*    |
|      |               | |      |              | |  Û   | *^U*    | |  û   | *^u*    |
|      |               | |      |              | |  Ü   | *"U*    | |  ü   | *"u*    |
|      |               | |      |              | |  Ý   | *'Y*    | |  ý   | *'y*    |
|      |               | |      |              | |  Þ   | *TH*    | |  þ   | *th*    |
|      |               | |      |              | |  ß   | *ss*    | |  ÿ   | *"y*    |