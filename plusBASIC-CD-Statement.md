# CD

**TYPE:** [_plusBASIC_ disk statement](BASIC-Statement-and-Function-Types)

---

**FORMAT:** CD

**Action:** prints the current directory path.

***Examples:***

```
CD
```
> Immediately after boot up prints the string "/"

**FORMAT:** CD [_path-spec_](plusBASIC-Path-Spec)

**Action:** Changes the current directory to the path specified by the path-spec.
- Prints "Ok" upon successful current directory change.
- Without and SD card inserted will print the "[No disk error](plusBASIC-Error-Messages)".
- An invalid directory path will print the "[File not found error](plusBASIC-Error-Messages)".

***Examples:***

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
> Changes current directory to the current directory. Essentialy does nothing.

```
CD ".."
```
> Changes current directory to parent directory of the current directory.

---

# CD$

**TYPE:** [_plusBASIC_ disk statement](BASIC-Statement-and-Function-Types)

---

**FORMAT:** CD$

**Action:** Returns a strings containing the current directory path.

***Examples:***

```
CD /roms
D$=CD$
PRINT D$
```
> Prints /roms