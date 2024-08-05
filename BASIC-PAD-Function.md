# PAD

**TYPE:** [_plusBASIC v0.22t_ string function](BASIC-Statement-and-Function-Types)

***

**FORMAT:** PAD$( _string_ , _length_ )

**Action:** Returns a string contain _string_ padded with spaces to length _length_.
  - _string_ is an expression that evaluates to a string
  - _length_ is an expression that evaluates to an integer in the range -255 through 255.
  - If _length_ is positive, spaces are added to the left.
    - If _string_ is longer than _length_, the first _length_ characters are returned. 
  - If _length_ is negative, spaces are added to the left.
    - If _string_ is longer than _length_, the last _length_ characters are returned. 
  - If _length_ is `0`, an empty string is returned.

***Examples:***

` PAD$("xyz",9) `
> Returns `"xyz      "`

` PAD$("xyz",-10)
> Returns `"       xyz"`

` PAD$("xyz",1)
> Returns `"x"`

` PAD$("xyz",-2)
> Returns `"yz"`

` PAD$("xyz",0)
> Returns `""`

***
**FORMAT:** PAD$( _string_ , _length_ , _char_ )

**Action:** As above, but the string is padded with _char_ instead of spaces.
  - _char_ is an expression that evaluates to either a string or an integer in the range 0 through 255.
    - If _char_ is an integer, the string is padded with the corresponding ASCII character.
    - If _char_ is a string, the first character is used as the pad character.
    - `Illegal quantity` results if _char_ is an empty string.

***Examples:***

` PAD$("xyz",9,"!")
> Returns `"xyz!!!!!!"`

` PAD$("xyz",-10,"@")
> Returns `"@@@@@@@xyz"`

` PAD$("xyz",5,0)
> Returns `"xyz££"`

` PAD$("xyz",-6,0)
> Returns `"£££xyz"`

