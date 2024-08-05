# BASIC Function and Statement Types

**Functions and Statements**

A _BASIC_ function is _BASIC_ subroutine that is called with or without comma-delineated arguments within parentheses.

    function(ar1,ar2$)

A _BASIC_ statement is a _BASIC_ command with or without space-delineated arguments and without parentheses.

    statement AR1 "some-arg"

A major difference between functions and statements is that a statement is executed and either succeeds or results in an error, while a function is an expression that returns a value, or can be evaluated to a value.



# BASIC Statement and Function Type Origins and Progression
- _BASIC_ statements and functions are from the original Aquarius BASIC ROMS present on the original hardware.   
- _Extended_ _BASIC_ statements and functions were added by the Extended BASIC add-on cartridge.
- _USB_ _BASIC_ statements and functions were present on various adapters.
- _MX_ _BASIC_ is a branch of the BASIC implementation that has some overlap and some differences.
- _plusBASIC_ statements and functions have been added with the development and implementation of the Aquarius+.

A key point is that _MX_ _BASIC_ and earlier run on the original Aquarius hardware, while _plusBASIC_ is specific the Aquarius+ firmware.


# List of Statement and Function Types
- BASIC arithmetic function (added for ABS, will change other math functions to this type)
- BASIC conversion function
- BASIC flow control statement
- BASIC system function (e.g. [KEY()](https://github.com/fvdhoef/aquarius-plus/wiki/BASIC-KEY-Function) )
- BASIC system statement
- USB BASIC disk statement (e.g. [LOAD](https://github.com/fvdhoef/aquarius-plus/wiki/BASIC-LOAD-Statement) )
- USB BASIC string function (e.g. [HEX$()](https://github.com/fvdhoef/aquarius-plus/wiki/BASIC-HEX-Function) )
- USB BASIC system function (e.g. [IN()](https://github.com/fvdhoef/aquarius-plus/wiki/BASIC-IN-Function) )
- USB BASIC system statement (e.g. [CALL](https://github.com/fvdhoef/aquarius-plus/wiki/BASIC-CALL-Statement) )
- _BASIC system statement (e.g. [CLEAR](https://github.com/fvdhoef/aquarius-plus/wiki/BASIC-CLEAR-Statement) )
- Extended BASIC I/O statement (e.g. [CLS](https://github.com/fvdhoef/aquarius-plus/wiki/BASIC-CLS-Statement) )
- plusBASIC disk statement
- plusBASIC graphics function
- plusBASIC graphics statement
- plusBASIC relational function
- plusBASIC system function
- plusBASIC system statement
- plusBASIC string function
