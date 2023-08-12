Below is a list of the common resource filetypes used on the Aquarius+ :

* **BAS**, Aquarius BASIC file - This file loads... it is functionally equivalent to a CAQ (Cassette) file.
* **BIT**, Aquarius Bitmap file - This 8k file stores a 320 x 200 pixel black and white bitmap file. When used in conjuction with the 1k of COLRAM, the black pixels take on the foreground color (ink), and the white pixels take on the background color (paper) within that 8x8 block of pixels.
* **CAQ**, Aquarius Cassette file- Originally designed as a means of "digitizing" cassette data, this file loads data in at... it is functionally equivalent to a BAS (BASIC) file.
* **CHR**, Programmable Character Generator file - This 2k file stores 8 bytes (one byte per row top to bottom) for each bitmap character, proceeding through all 256 characters.
* **MAP**, Tilemap Data file - This ??k file references
* **PAL**, Aqarius Color Palette file - This 48 byte file stores the RGB values of the sixteen colors of a custom palette.
* **ROM**, Aquarius ROM file - This stores a ROM image file (8k or 16k), usually serving as a cartridge loaded in at $C000.
* **SCR**, Screen RAM file - This 2k file stores 1k of CHARRAM followed by 1k of COLRAM, including the two slots of 24 bytes after each section.
* **SPR**, Sprite file - ???
* **TIL**, Tile Data file - This ??? files stores...

All other file suffixes are treated as raw binary data.
