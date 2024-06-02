# JOY

**TYPE:** _USB BASIC system statement

***

**FORMAT:** JOY ( _stick_ )

**Action:** descriptive text
  - Action: Reads integer input value from *stick*, where:
    - `0` will read left or right control pad
    - `1` will read left control pad only
    - `2` will read right control pad only

***Examples:***

` PRINT JOY(0) `
> Prints input value of either/both control pads (not effective in immediate mode).

```
10 PRINT JOY(1)
20 GOTO 10 
```
> Continuously reads and prints the input value from only the left control pad.
