# plusBASIC Enhancements

*This is an incomplete list of enhancements to Aquarius BASIC*

  - [Hexadecimal integer literals](Integer-Constants#hexadecimal-constants) using the syntax `$hexdigits`.
  - Hexadecimal string literals using the syntax `$"hexdigits"`.
  - [Integer ASCII constants](Integer-Constants#ASCII-constants) using the syntax `'x'`.
  - Line labels using the syntax `_labelname`
  - **Currently BROKEN:** String substitution using the syntax `"Foo %% bar %% baz" % ( expression, expression)`.
  - Optional unquoted operands when issuing the commands `CD`, `DEL`, `DIR`, and `MKDIR` in direct mode.
  - Subroutine argument passing using the syntax `GOSUB lineref: ARGS expr, expr, expr,...` and `ARGS var, var, var`.
  - Enabling and disabling Turbo mode usinge [SET FAST](BASIC-SET-FAST-Statement) and/or [control keys](Keyboard#plusbasic-control-keys).
  - Enabling and disabling key repeat using [control keys](Keyboard#plusbasic-control-keys) in direct mode or `SET KEY` in a program.
  - Buffering a custom character ROM using `LOAD CHRSET` and switching between the AQUASCII, Latin-1, and custom character sets using [control keys](Keyboard#plusbasic-control-keys) in direct mode or [USE CHRSET](BASIC-USE-CHRSET-Statement) in a program.
