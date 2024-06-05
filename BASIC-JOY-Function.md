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
| Switch | Decimal | Hex  | 
| :----: | :-----: | :--: | 
|  K1    |    64   |  40  | 
|  K2    |   132   |  84  | 
|  K3    |   160   |  A0  | 
|  K4    |    32   |  20  | 
|  K5    |   130   |  82  | 
|  K6    |   129   |  81  | 
|  P1    |     2   |  02  | 
|  P2    |    18   |  12  | 
|  P3    |    19   |  13  | 
|  P4    |     3   |  03  | 
|  P5    |     1   |  01  | 
|  P6    |    17   |  11  | 
|  P7    |    25   |  19  | 
|  P8    |     9   |  09  | 
|  P9    |     8   |  08  | 
|  P10   |    24   |  18  | 
|  P11   |    28   |  1C  | 
|  P12   |    12   |  0C  | 
|  P13   |     4   |  04  | 
|  P14   |    20   |  14  | 
|  P15   |    22   |  16  | 
|  P16   |     6   |  06  | 

***Examples:***

` PRINT JOY(0) `
> Prints input value of either/both control pads (not effective in immediate mode).

```
10 PRINT JOY(1)
20 GOTO 10 
```
> Continuously reads and prints the input value from only the left control pad.
