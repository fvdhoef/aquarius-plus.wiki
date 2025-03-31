## LOAD BITMAP
**FORMAT:** LOAD BITMAP *filespec*

**Action:** Loads bitmap file into Video RAM.
 - The bitmap type and data is automatically detected based on the file length.
   - See [Bitmap Files](Resource-Graphics#bitmap-file-format).
 - Error 49, `Bad file` results if the file is not a valid bitmap file.
 - Error 50, `File not found` results if the file does not exist.

## LOAD COLORMAP
**FORMAT:** LOAD COLORMAP *filespec*

**Action:** Loads a color map file into Video RAM.
 - 
   - See [Bitmap Files](Resource-Graphics#bitmap-file-format).
 - Error 49, `Bad file` results if the file is not a valid color map file.
 - Error 50, `File not found` results if the file does not exist.
