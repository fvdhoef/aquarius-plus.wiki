# CLEAR

**TYPE:** [BASIC memory statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** CLEAR

**Action:** Clears BASIC workspace.
  - All simple variable and array definitions are discarded, freeing the variable space.
  - The machine stack is reset, clearing all FOR loops and active GOSUBs.
  - All string string refences are discarding, freeing string space.
  - ON ERROR error traps are cleared and ERR and ERRLINE are set to 0. 
  - The BASIC program is preserved.

**FORMAT:** CLEAR _integer_

**Action:** As above but sets the amount of string space.
  - _integer_ is the new size of string space bytes.
  - The default string space size is 1024 bytes.

**FORMAT:** CLEAR _integer_ , _address_

**Action:** As above but sets the top of BASIC memory
  - The end of BASIC memory is set to 1 less than _address_.
  - The default top of memory is address 49152.

***
_plusBASIC v0.22v enhancement_

**TYPE:** [plusBASIC system statement](BASIC-Statement-and-Function-Types)

**FORMAT:** CLEAR _array_list_

**Action:** Clears the data in the specified array(s)
  - _array_list_ is one or more array reference in the form *_var_ or *_var_$ seperated by commas.
  - All the bytes in the array data are set to 0, setting all elements of a numeric array to 0, and all elements of a string array to "".
  - A garbge collection is done when a string array is specfied.

***
# COMPARE

**TYPE:** [_plusBASIC_ relational function](BASIC-Statement-and-Function-Types)

***
**FORMAT:** COMPARE ( * _array1_, * _array2_ )

**Action:** Compares two arrays.
  - _array1_ and _array2_ are array variable names with no parentheses after them.
    - `Undimensioned array error` if either array has not be defined with the `DIM` statement.
  - Returns:
    - `-1` (True) if both arrays contain identical data.
    - `0` (False) if the array contents differ or the array sizes are not the same.

<details><summary>Examples:</summary>

```
DIM A(1),B(1),C(2)
PRINT COMPARE(*A,*B)
PRINT COMPARE(*A,*C)
A(1)=9
PRINT COMPARE(*A,*B)
```
> Prints `-1`, `0`, and `0`

</details>

***
**FORMAT:** COMPARE ( _address1_ , _address2_ , _length_ )

**Action:** Compares two sections of memory.
 - _address1_ is the address to start comparing from, in any of the following formats:
   - **_address_** to copy from main memory.
   - **@ _page_ , _offset_** to copy from paged memory.
   - **! _ext_addr_** to copy from extended memory.
 - _address1_ is the address to start comparing against, in any of the following formats:
   - **_address_** to copy to main memory.
   - **@ _page_ , _offset_** to copy to paged memory.
   - **! _ext_addr_** to copy to extended memory.
 - *length* is the number of bytes to compare.
 - Different formats may be used for _address1_ and _address2_.

<details><summary>Examples:</summary>

` PRINT COMPARE(15000,32000,256) `
> Returns -1 if the 256 bytes starting at address 15000 match the 256 bytes starting at address 32000. 

` PRINT COMPARE(@40,100,20000,200) `
> Compares 200 bytes at address 100 of page 40 with 200 bytes at address 20000 in main memory.

` PRINT COMPARE(12288,@41,0,1024) `
> Compares 1024 bytes of memory at address 12288 in main memory with 1024 bytes at address 0 of page 41.

` PRINT COMPARE(@50,500,@51,1000,500) `
> Compares 200 bytes at address 50 of page 50 with 1024 bytes at address 0 of page 51.

</details>

***
# COPY

**TYPE:** [_plusBASIC_ Memory Statement](BASIC-Statement-and-Function-Types)

**FORMAT:** COPY _source_ , _length_ TO _destination_

**Action:** Copies bytes from one part of main memory to another.
 - _source_ is the address to start copying from, in any of the following formats:
   - **_address_** to copy from main memory.
   - **@ _page_ , _offset_** to copy from paged memory.
   - **! _ext_addr_** to copy from extended memory.
 - *length* is the number of bytes to copy.
 - *destination* is the address to copy to, in any of the following formats:
   - **_address_** to copy to main memory.
   - **@ _page_ , _offset_** to copy to paged memory.
   - **! _ext_addr_** to copy to extended memory.
 - Different formats may be used for _source_ and _destination_.
 - If the blocks of memory overlap, COPY will handle it correctly.

**Advanced:** Main memory to main memory copy uses the LDIR or LDDR machine language instruction, making it faster than copies to and from paged memory.

<details><summary>Examples:</summary>

` COPY $3000,1000 TO $8000 `
> Copies screen RAM to main memory addresses 32768 through 33667.

` COPY 36,$F800,2048 TO $3000 `

` COPY @20,$2000,1000 TO @37,$2000 `

> Copies the 1bpp bitmap color RAM to the video RAM buffer.

</details>

***
**FORMAT:** COPY @ *src_page* TO @ *dest_page*

**Action:** Copies an entire page of memory to another page of memory.
 - *src_page* is the page to copy from and must be in the range 0 through 63.
 - *source* is the starting address in the page to copy from and must be in the range 0 to 16383.
 - An _Illegal Quantity_ error occurs if any argument is out of its respective range.

**Advanced:** Whole page copy uses the LDIR machine language instruction, making it faster than paged memory address to address copies.

<details><summary>Examples:</summary>
` COPY @20 TO @37 `

> Copies Video RAM to RAM page 37.

` COPY @37 TO @20 `

> Copies RAM page 37 to Video RAM.

</details>

# LEN

**TYPE:** _BASIC_ [Variable Function](BASIC-Statement-and-Function-Types)

**FORMAT:** LEN ( _string_ )

**Action:** Returns the number of characters in the specified string expression. 
 - _string_ is the string expression to be evaluated.
 -  Non-printed characters and blanks are counted.

<details><summary>Examples:</summary>

```
CC$ = "AQUARIUS+ COMPUTER": PRINT LEN(CC$)

  18
```

</details>

***
**FORMAT:** LEN ( * _array_ )

**Action:** Returns the length in bytes of the data portion of the specified array.
 - _array_ is the name of the array to be evaluated.
 - [Undimensioned array error](plusBASIC-Error-Messages) results if the specified array has not been defined using [DIM](#DIM).
 - [Type mismatch error](plusBASIC-Error-Messages) results if the specified array is not numeric.
