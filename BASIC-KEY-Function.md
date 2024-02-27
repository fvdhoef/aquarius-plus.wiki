# KEY

**TYPE:** _BASIC_ system function

***

**FORMAT:** KEY ( _kbd-matrix-idx_ )

**Action:** Returns a logical value (0 = FALSE, !0 = TRUE) when the key indicated by _kbd-matrix-idx_
  - _kbd-matrix-idx_ is the matrix index value of the key to check
```
'=',$08,':',$0D,';','.',$9D,$7F ; Backspace, Return, INS DEL |  0, 1, 2, 3, 4, 5, 6, 7,
'-','/','0','p','l',',',$8F,$8E ; CsrUp, CsrRt               |  8, 9,10,11,12,13,14,15,
'9','o','k','m','n','j',$9E,$9F ; CsrLf, CsrDn               | 16,17,18,19,20,21,22,23,
'8','i','7','u','h','b',$9B,$9A ; Home, End                  | 24,25,26,27,28,29,30,31,
'6','y','g','v','c','f',$8A,$8B ; PgUp, PgDn                 | 32,33,34,35,36,37,38,39,
'5','t','4','r','d','x',$89,$88 ; Pause, PrtScr              | 40,41,42,43,44,45,46,47,
'3','e','s','z',' ','a',$9C,$8C ; Menu, Tab                  | 48,49,50,51,52,53,54,55,
'2','w','1','q', 0 , 0 , 0 , 0  ;                            | 56,57,58,59,60,61,62,63
```
  - Illegal Quantity error results if the _keyboard-matrix-index_ is not between 0-63.

***Examples:***

` PRINT KEY(3) ` ...and keep the RETURN key pressed.
> Prints `-1` because the RETURN key was pressed when evaluated.

` PRINT KEY(0) ` ...with no other key pressed.
> Prints `0` because the EQUAL key was NOT pressed when evaluated.

``` 
100 REM Check for "w" key
200 if key(57) then print "w"
300 print" "
400 goto 100

```
> Prints the letter "w" whenever the "w" key is pressed, and the letters scroll up the screen.
