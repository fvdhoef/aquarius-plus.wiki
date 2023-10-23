# USE CHRSET

**TYPE:** _plusBASIC_ graphics statement

***

**FORMAT:** USE CHRSET _chrset_

**Action:** Selects the specified character set.
  - _chrset_ specifies the character set to use. Valid values are 0
    - 1 - The built in standard AQUASCII character ROM.
    - 2 - The built in Latin-1 extended character ROM.
    - 3 - The custom character set in the character ROM buffer.
      - Use `LOAD CHRSET` to populate the buffer.

