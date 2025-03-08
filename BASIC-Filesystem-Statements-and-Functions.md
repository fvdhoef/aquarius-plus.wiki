BASIC Filesystem Statements and Functions

# CD

**TYPE:** [_USB BASIC_ filesystem statement](BASIC-Statement-and-Function-Types)

**FORMAT:** CD

**Action:** Displays the current directory path.

<details><summary>Examples:</summary>

```
CD
```
> Immediately after boot up prints the string "/"

</details>

**FORMAT:** CD _path-spec_

**Action:** Changes the current directory to the specified directory path.
- _[path-spec](#path-spec)_ specifies the directory to change to.
- Prints "Ok" upon successful current directory change.
- [No disk error](plusBASIC-Error-Messages) results if SD card is not present.
- [File not found error](plusBASIC-Error-Messages) if the specified directory does not exist

<details><summary>Examples:</summary>

```
CD "/"
```
> Changes current directory to root directory of the SD Card.

```
CD "/roms"
```
> Changes current directory to /roms/ directory of the SD Card.

```
CD "/roms/"
```
> Changes current directory to /roms/ directory of the SD Card.

```
CD "."
```
> Changes current directory to the current directory. Essentially does nothing.

```
CD ".."
```
> Changes current directory to parent directory of the current directory.

</details>

---

# CD$

**TYPE:** [_plusBASIC_ filesystem function](BASIC-Statement-and-Function-Types)

---

**FORMAT:** CD$

**Action:** Returns a string containing the current directory path.

<details><summary>Examples:</summary>

```
CD /roms
D$=CD$
PRINT D$
```
> Prints /roms

</details>

# DEL

**TYPE:** _USB BASIC_ [filesystem statement](BASIC-Statement-and-Function-Types)

**FORMAT:** DEL _path_spec_

**Action:** Delete file or directory.
  - _[path-spec](#path-spec)_ specifies the file or directory to delete.
  - ??? error occurs if file or directory does not exist.
  - ??? error occurs if a directory that is not empty is specified.

# DIR

**TYPE:** _USB BASIC_ [filesystem statement](BASIC-Statement-and-Function-Types)

**FORMAT:** DIR

**Action:** Displays a listing of the current directory.

:warning: [File not found error](plusBASIC-Error-Messages) will result if the SD Card is not present. :warning:

***
**FORMAT:** DIR _path-spec_

**Action:** Displays a listing of the contents of the specified directory.
 - _[path-spec](#path-spec)_ specifies directory to list the contents of.
 - _File not found error_ results if the specified directory does not exist.

***
# MKDIR

**TYPE:** [_USB BASIC_ filesystem statement](BASIC-Statement-and-Function-Types)

**FORMAT:** NKDIR _path_spec_

**Action:** Creates a directory.
 - _[path-spec](#path-spec)_ specifies directory to create.
 - **details here*

***
# Path-String

A _path-string_ is a string expression containing a path and/or filename.
  - **details here**

<details><summary>Examples:</summary>

**No examples yet**

</details>

***
# Path-Spec
 A _path-spec_ specifies a path and/or file name.
  - A _path_spec_ normally consists of a string expression.
  - In immediate mode only, a _path_spec_ may be an unquoted literal string, subject to the following rules:
    - The string may not contain spaces or a colon.
      - To specify file/path names that contain these characters, enclose the name in quotes.
    - This option is only available for file-system commands that take a single file/path as an argument.

<details><summary>Examples:</summary>

**No examples yet**

</details>
