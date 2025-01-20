# RGB

**TYPE:** [_plusBASIC_ graphics function](BASIC-Statement-and-Function-Types)

***

**FORMAT:** RGB( _red_ , _green_ , _blue_ )

**Action:** Returns an integer representing a single RGB palette entry.
   - _red_, _green_, and _blue_ are integer expressions specifying the intensity of each primary color.
   - Illegal quantity results if any argument is not in the range 0 through 15.

***Examples:***

` RGB(0,0,0) `
> Returns 0 (black)

` RGB$(15,15,15) `
> Returns 4095 (white)


# RGB$

**TYPE:** [_plusBASIC_ graphics function](BASIC-Statement-and-Function-Types)

***

**FORMAT:** RGB$( _red_ , _green_ , _blue_ )

**Action:** Returns a two-byte binary string containing a single RGB palette entry.
   - _red_, _green_, and _blue_ are integer expressions specifying the intensity of each primary color.
   - Illegal quantity results if any argument is not in the range 0 through 15.

***Examples:***

` RGB$(0,0,0) `
> Returns an RGB$ string representing the color black.

` RGB$(15,15,15) `
> Returns an RGB$ string representing the color white.
