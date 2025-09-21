# FILEDIR$

**TYPE:** plusBASIC _v0.21i_ [String Function

**FORMAT:** FILEDIR$ ( _filespec_ )

**Action:** Returns the directory portion of a file specification.
 - _filespec_ is a string containing the file specification.
 - Returns an empty string if the filespec does not contain directory name(s),

<details><summary>Examples:</summary>

```
FILEDIR$("file.ext")
```
> Returns string with length 0.

```
FILEDIR$("/no_ext")
```
> Returns string `/`

```
FILEDIR$("/a/b/file.tmp")
```
> Returns string `/a/b/`

```
FILEDIR$("a/")
```
> Returns string `a/`

</details> 

***
# FILEEXT$

**TYPE:** plusBASIC _v0.21i_ [String Function

**FORMAT:** FILEDIR$ ( _filespec_ )

**Action:** Returns the extension portion of a filename.
 - _filespec_ is a string containing the filename.
 - Returns an empty string if the filename does not contain and extension.

<details><summary>Examples:</summary>

```
FILEEXT$("file.ext")
```
> Returns string `ext`

```
FILEEXT$("no_ext")
```
> Returns string with length 0.

```
FILEEXT$("/a/b/file.tmp")
```
> Returns string `tmp`

```
FILEEXT$("a/")
```
> Returns string with length 0.

</details> 

***
# TRIMDIR$

**TYPE:** plusBASIC _v0.21i_ [String Function

**FORMAT:** TRIMDIR$ ( _filespec_ )

**Action:** Returns a file specification with the directory portion removed.
 - _filespec_ is a string containing the file specification.
 - Returns an empty string if _filespec_ contains only directory name(s).

<details><summary>Examples:</summary>

```
TIMRDIR$("file.ext")
```
> Returns string `file.ext`

```
TRIMDIR$("/no_ext")
```
> Returns string `no_ext`

```
TRIMDIR$("/a/b/file.tmp")
```
> Returns string `file.tmp`

```
TRIMDIR$("a/")
```
> Returns string with length 0.

</details> 

***
# TRIMEXT$

**TYPE:** plusBASIC _v0.21i_ [String Function

**FORMAT:** TRIMEXT$ ( _filespec_ )

**Action:** Returns a filename with the extension removed.
 - _filespec_ is a string containing the filename.
 - Returns an empty string if _filespec_ contains only an extension.

<details><summary>Examples:</summary>

```
TIMRDIR$("file.ext")
```
> Returns string `file`

```
TRIMDIR$("/no_ext")
```
> Returns string `/no_ext`

```
TRIMDIR$("/a/b/file.tmp")
```
> Returns string `/a/b/file`

```
TRIMDIR$(".txt")
```
> Returns string with length 0.

</details> 
