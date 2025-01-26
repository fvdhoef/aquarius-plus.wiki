BASIC Filesystem Statements and Functions

# CD

**TYPE:** [_USB BASIC_ filesystem statement](BASIC-Statement-and-Function-Types)

---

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
- _path-spec_ is the directory to change to.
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

# DIR

**TYPE:** _USB BASIC_ [filesystem statement](BASIC-Statement-and-Function-Types)

**FORMAT:** DIR

**Action:** Displays a listing of the current directory.

:warning: [File not found error](plusBASIC-Error-Messages) will result if the SD Card is not present. :warning:

***
**FORMAT:** DIR _path-spec_

**Action:** Displays a listing of the specified directory.
 - _path-spec_ is a string containing the directory to be listed.
 - _File not found error_ results if the specified directory does not exist.
