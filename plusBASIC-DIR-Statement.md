# DIR

**TYPE:** [_plusBASIC_ disk statement](BASIC-Statement-and-Function-Types)

---

**FORMAT:** DIR

**Action:** 

DIR without arguments will print the directory listing of the current directory.

**FORMAT:** DIR _path-spec_

**Action:** 

Prints the contents of the directory at _path-spec_.  _path-spec_ must be an directory path that exists on the ESP: or SD Card devices, otherwise it prints [File note found error](plusBASIC-Error-Messages).  

:warning:

In some cases will print the [File note found error](plusBASIC-Error-Messages) when the error is actually that the SD Card is not present.

:warning: