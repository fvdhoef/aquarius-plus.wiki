# JOY

**TYPE:** _USB BASIC system statement

***

**FORMAT:** JOY ( _stick_ )

**Action:** descriptive text
  - Action: Reads integer input value from *stick*, where:
    - `0` will read left or right control pad
    - `1` will read left control pad only
    - `2` will read right control pad only

**Controller Layout:**
```
+------------------------+
|    [K1]  [K2]  [K3]    |
|    [K4]  [K5]  [K6]    | 
|                        | 
|      P12 P13 P14       | 
|   P11      |     P15   | 
|       \    |   /       | 
|   P10  \   |  /  P16   | 
|         \  | /         | 
|   P9 ------*------ P1  | 
|          / |  \        | 
|    P8   /  |   \  P2   | 
|        /   |    \      |
|     P7     |      P3   | 
|        P6  P5  P4      | 
+------------------------+ 
```

**Return Values:**
| Switch | Hex  | Decimal | 
| :----: | :--: | :-----: | 
|  K1    |  BF  |   191   | 
|  K2    |  7B  |   123   | 
|  K3    |  5F  |    95   | 
|  K4    |  DF  |   223   | 
|  K5    |  7D  |   125   | 
|  K6    |  7E  |   126   | 
|  P1    |  FD  |   253   | 
|  P2    |  ED  |   237   | 
|  P3    |  EC  |   236   | 
|  P4    |  FC  |   252   | 
|  P5    |  FE  |   254   | 
|  P6    |  EE  |   238   | 
|  P7    |  E6  |   230   | 
|  P8    |  F6  |   246   | 
|  P9    |  F7  |   247   | 
|  P10   |  E7  |   231   | 
|  P11   |  E3  |   227   | 
|  P12   |  F3  |   243   | 
|  P13   |  FB  |   251   | 
|  P14   |  EB  |   235   | 
|  P15   |  E9  |   233   | 
|  P16   |  F9  |   249   | 

***Examples:***

` PRINT JOY(0) `
> Prints input value of either/both control pads (not effective in immediate mode).

```
10 PRINT JOY(1)
20 GOTO 10 
```
> Continuously reads and prints the input value from only the left control pad.
