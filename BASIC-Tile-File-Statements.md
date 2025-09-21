# LOAD TILEMAP
**FORMAT:** LOAD TILEMAP *filespec*

**Action:** Loads tilemap file into Video RAM.
 - The tilemap format is automatically detected.
   - See _Tile File Formats_.
 - `Bad file error` results if the file is not a valid tilemap file.
 - `File not found error ` results if the file does not exist.

# LOAD TILESET
_**Note:** Tile definitions can also be loaded from a string array file (See **SET TILE**)_

**FORMAT:** LOAD TILESET *filespec*

**Action:** Loads tile definitions from a file into Video RAM.
  - The tile definitions are loaded into video RAM starting at tile index 0.
  - `_Bad file error_` results if the file length is not a multiple of 32 or the tile data overruns the end of Video RAM.
 
**FORMAT:** LOAD TILESET INDEX _tileno_ *filespec*

**Action:** As above but loads starting at the specified tile index.
  - _tileno_ is the first tile index to be written.
  - `Illegal quantity error` results if _tileno_ is greater than 512.

**FORMAT:** LOAD TILESET OFFSET _tileofs_ *filespec*

**Action:** As above but loads relative to the end of the graphics screen data.
  - The starting tile index is calculated by adding _tileofs_ to one of the following:
    - _Graphics off_: 0
    - _Tilemap mode_: 128
    - _1bpp bitmap mode: 288
    - _4bpp bitmap mode: 500

# SAVE TILEMAP
**FORMAT:** SAVE TILEMAP *filespec*

**Action:** Saves tilemap from Video RAM to file.
  - The entire tilemap is saved into a _standard format_ tilemap file.

***
# SAVE TILESET
**FORMAT:** SAVE TILESET *filespec* , _index_ , _count_

**Action:** Saves contiguous set of tile definitions from Video RAM to file.
  - _index_ is the tile index to start saving from.
  - _count_ is the number of tile definitions to save.

***
# TILEOFFSET 

**TYPE:** _plusBASIC_ graphics function

**FORMAT:** TILEOFFSET

_Coming soon._

***
**FORMAT:** TILEOFFSET (_gfxmode_)

_Coming soon._

