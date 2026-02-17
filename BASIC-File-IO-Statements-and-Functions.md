# OPEN

**Format:** OPEN _filespec_ FOR _mode_ AS _numvar_

**Action:** Opens a file for input and/or output.
  - _filespec_ specifies the file to be opened.
  - _mode_ specifies how the file will be opened. Valid options are:
    - `INPUT` - Opens file for reading only.
    - `OUTPUT` - Opens file for writing only.
    - `APPEND` - Opens file for writing starting at the current end of the file.
    - `RANDOM` - Opens file for reading and writing.
  - _numvar_ is a numeric variable which will contain the channel of the opened file.

***
# OUTPUT#

**Format:** OUTPUT# _channel_ , _io_list_

**Action:** Writes specified data to file
  - _channel_ is the channel opened to the file
    - It is the same variable used with the `AS` clause of the OPEN statement.
  - _io_list_ is a series of expression separated by semicolons or commas.
    - When a semicolon is used, the two expressions are output without any characters between them.
      - If _io_list_ ends with a semicolon, no line terminator is written.
    - When a comma is used, a tab character (`CHR$(9)`) is output between the two expressions.
      - If _io_list_ ends with a comma, the output data is terminated with a tab character.
    - If _io_list_ ends with neither a semicolon or comma, the output data is terminated with a carriage return and line feed.

<details><summary>Examples:</summary>

_Coming soon._

</details>

***
# LINE INPUT

_Coming soon._

***
# READ

_Coming soon._

***
# WRITE

_Coming soon._

***
# CLOSE

_Coming soon._

***
# FILEPOS

_Coming soon._

***
# SET FILE 

_Coming soon._
