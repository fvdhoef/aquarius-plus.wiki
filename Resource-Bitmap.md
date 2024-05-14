# Bitmap File Format

## 1 bit per pixel bitmap

**Legacy**
A snapshot of the bitmap data in Video RAM and corresponding palette definition.

| Start | End  | Description        |
| :---: | :--: | :----------------- |
|   0   | 7999 | Bitmap pixel data  |
| 8000  | 8031 | Palette definition |
| 8032  | 8191 | Undefined data     |
| 8192  | 9192 | Bitmap color data  |

A legacy format file can be created using the following code:
```
POKE @20,8000,GETPALLET$(1)
SAVE filename$,@20,0,9192
```

**Standard**

| Start | End  | Description        |
| :---: | :--: | :----------------- |
|   0   | 7999 | Bitmap pixel data  |
| 8000  | 8999 | Bitmap color data  |
| 9000  | 9031 | Palette definition |

This is the format of files created by the `SAVE BITMAP` statement.

**Portable**

| Start | End  | Description        |
| :---: | :--: | :----------------- |
|   0   | 7999 | Bitmap pixel data  |
| 8000  | 8999 | Bitmap color data  |

Identical to the Commodore 64 Doodle file format.

