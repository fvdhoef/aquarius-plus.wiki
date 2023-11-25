# Numeric and String Literals

## Integer literals

<details><summary>Integer literals are whole numbers (numbers without decimal points).</summary> 

Integer literals must be between -65535  and +65535. Integer literals do not have decimal points or commas between digits. 
If the plus (+) sign is left out, the literal is assumed to be a positive number. 
Zeros coming before a literal are ignored and shouldn't be used since they waste memory and slow down your program, but won't cause an error. 
Integers are stored in memory as two-byte binary numbers. 

Some examples of integer literals are:
 + `   -12`
 + `  8765`
 + `-32768`
 + `   +44`
 + `     0`
 + `-32767`
  
**_NOTE: Do NOT put commas inside any number. For example, always type 32,000 as 32000. If you put a comma in the middle of a number you will get the BASIC error message ?SYNTAX ERROR._**

**_Advanced:_** Integers are stored in memory as [Floating-Point Numbers](Floating-Point-literals).

</details>

### _plusBASIC enhancements_

#### Hexadecimal literals
<details><summary>Hexadecimal literals consist of syntax is a dollar sign followed a series of hexadecimal digits</summary>

The hexadecimal number must be between $0 and $FFFF (0 through 65525).
Any number of zero is allowed directly after the dollar sign, but they will slow down your program.

Some examples of Hexadecimal integer literals are:
 + `  $42`
 + ` $00A`
 + `$8123`
 + `$C002`
 + `$FFFF`

#### ASCII literals
ASCII literals evaluate to the ASCII value of a character. The syntax is a single quote, a single character, and another single quote. Both the start and end quote must be there, and must be one and only one character between them. Any printable character is allowed, even a single quote.

Some examples of ASCII literals are:
 + `' '`
 + `'0'`
 + `'''`
 + `'@'`
 + `'z'`

**Note:** '_x_' is functionally identical to ASC("_x_").

</details>

## String literals
String literals are groups of alphanumeric information like letters,  numbers and symbols. 
When you enter a string from the keyboard, it can have any length up to the space available in a 72-character line
(that is, any character spaces NOT taken up by the line number and other   required parts of the statement).

A string literal can contain blanks, letters, numbers, and punctuation. 
The double quote mark (") character cannot be included in a string because it is used to define the beginning and end of the string.
A string can also have a null value-which means that it can contain no character data. 
You can leave the ending quote mark off of a string if it's the last item on a line.

Some examples of string constants are:
  + ` "" ` _(a null string)_
  + ` "HELLO" `
  + ` "$25,000.00" `
  + ` "NUMBER OF EMPLOYEES" `

***
### _plusBASIC enhancements_

#### Hexadecimal string literals

A hexadecimal string literal consists of a series of hexadecimal numbers corresponding to the ASCII values of the characters in the string.

Each character in the string is represented by two consecutive hexadecimal digits.

