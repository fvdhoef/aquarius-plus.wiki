# JOY

**TYPE:** [_USB BASIC_ system statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** JOY ( _stick_ )

**Action:** descriptive text
  - Action: Reads integer input value from *stick*, where:
    - `0` will read left or right control pad
    - `1` will read left control pad only
    - `2` will read right control pad only

**Return Values:**
```
 +-----------------------+
 |                       |
 |  [ 64]  [132]  [160]  |
 |                       |
 |  [ 32]  [130]  [129]  |
 |                       |
 |                       |
 |       12  4  20       |
 |    28     |     22    |
 |       \   |   /       |
 |  24    \  |  /    6   |
 |         \ | /         |
 |  8 -------*------- 2  |
 |         / | \         |
 |   9    /  |  \   18   |
 |       /   |   \       |
 |     25    |    19     |
 |       17  1  3        |
 |                       |
 +-----------------------+
```

***Examples:***

` PRINT JOY(0) `
> Prints input value of either/both control pads (not effective in immediate mode).

```
10 PRINT JOY(1)
20 GOTO 10 
```
> Continuously reads and prints the input value from only the left control pad.

***

# JOY$

**TYPE:** [_USB BASIC_ system statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** JOY$ ( _controller_ )
