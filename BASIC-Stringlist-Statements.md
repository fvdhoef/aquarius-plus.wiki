# DEF BYTELIST

**TYPE:** _plusBASIC_ string statement

**FORMAT:** DEF BYTELIST _var$_ = _byte_list_

**Action:** Creates a string list of 8-bit numbers.
  - Each number will be stored as one characters, making the resulting string length the same as that of the list.
  - _[Illegal Quantity error](plusBASIC-Error-Messages)_ results if number is not in the range -256 through 255.
  - Numbers less than 0 are treated as twos-complement, resulting in binary value of 256 + number.

***
# DEF INTLIST

**TYPE:** _plusBASIC_ string statement

**FORMAT:** DEF INTLIST _var$_ = _integer_list_

**Action:** Creates a string list of 16-bit numbers.
  - Each number will be stored as two characters, making the resulting string length twice that of the list.
  - _[Illegal Quantity error](plusBASIC-Error-Messages)_ results if number is not in the range -65535 through 65535.
  - Numbers less than 0 are treated as twos-complement, resulting in binary value of 65536 + number.

***
