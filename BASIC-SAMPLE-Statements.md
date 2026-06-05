# LOAD SAMPLE
**TYPE:** _BASIC_ File I/O statement

**FORMAT:** LOAD SAMPLE @ _page_ , _offset_

_coming soon_

***
**FORMAT:** LOAD SAMPLE ! _ext_address_

_coming soon_

***
# PLAY SAMPLE
**TYPE:** _BASIC_ System statement

**FORMAT:** PLAY SAMPLE @ _page_ , _offset_

Action: Plays an 8-bit digital sample stored stored in paged memory.
 - _@page_ is a number in the range 0 through 63 that specifies the memory page on which the sample data resides.
 - _offset_ is a number in the range 0 through 16383 that specifies the starting address within the memory page.

<details><summary>Examples:</summary>

```
LOAD "file.saq",@40,0 `
PLAY SAMPLE @40,0 `
```
> Plays the audio sample "file.saq" stored on page @40, starting at address 0.

</details>

***
**FORMAT:** PLAY SAMPLE ! _ext_address_

Action: As above, but using extended address notation.

 - _ext_address_ is a number in the range `0` through ??? that specifies the sample data address relative to the start of paged RAM.

***
**FORMAT:** PLAY SAMPLE _filespec_

_coming soon_

***
# Creating a digital sample file:

1. Open an audio file in Audacity and edit as desired.
2. Select File --> Export Audio, then options...
   - Format: Other uncompressed files
   - Channels: Mono
   - Sample Rate: 8000, 11025, or 16000
   - Header: RAW
   - Encoding: Unsigned 8-bit PCM
   - ...and click Export
3. Ensure you have [Python3](https://www.python.org/downloads/) installed.
4. At the command line execute [raw2saq.py](https://github.com/RevCurtisP/AquariusPlus/tree/main/util)...
   - python raw2saq.py filename.raw filename.saq rate
   - ...where rate is 8000, 11000, or 16000
