# JOY

**TYPE:** [_USB BASIC_ system statement](BASIC-Statement-and-Function-Types)

**FORMAT:** JOY ( _stick_ )

**Action:** Reads the Aquarius game controller(s).
  - _stick_ is an integer value specifying which control pad to read.
    - `0` will read left or right control pad
    - `1` will read left control pad only
    - `2` will read right control pad only

<details><summary>Return Values</summary>

```
 +-----------------------+
 |  [ 64]  [132]  [160]  |
 |  [ 32]  [130]  [129]  |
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
 +-----------------------+
```

</details>

<details><summary>Examples</summary>

` PRINT JOY(0) `
> Prints input value of either/both control pads (not effective in immediate mode).

```
10 PRINT JOY(1)
20 GOTO 10 
```
> Continuously reads and prints the input value from only the left control pad.

</details>

***

# JOY$

**TYPE:** [_USB BASIC_ system statement](BASIC-Statement-and-Function-Types)

**FORMAT:** JOY$ ( _controller_ )

**Action:** Reads a paired Xbox Bluetooth controller.
  - _controller_ is an integer value specifying the controller ID.
    - At this time the Aquarius<sup>+</sup> only supports one controller is supported (ID `0`).
  - Returns an 8 character binary string containing the controller state (see table below).
    - Returns a string with length 0 if no controller is found.

<details><summary>Result String</summary>

|  Byte   |    Type    | Control       |
| :-----: | :--------: | :-------------|
|  **1**  |  _Signed_  | Left stick X  |
|  **2**  |  _Signed_  | Left stick Y  |
|  **3**  |  _Signed_  | Right stick X |
|  **4**  |  _Signed_  | Right stick Y |
|  **5**  | _Unsigned_ | Left trigger  |
|  **6**  | _Unsigned_ | Right trigger |
| **7-8** | _BitFlags_ | Buttons       |

|  Bit  | Button              |   Bit  | Button                |
| :---: | :------------------ | :----: | :-------------------- |
| **0** | A                   |  **8** | Right stick button    |
| **1** | B                   |  **9** | Left shoulder button  |
| **2** | X                   | **10** | Right shoulder button |
| **3** | Y                   | **11** | D-pad up              |
| **4** | View                | **12** | D-pad down            |
| **5** | Guide (Xbox button) | **13** | D-pad left            |
| **6** | Menu                | **14** | D-pad right           |
| **7** | Left stick button   | **15** | Share<sup>*</sup>     |

\* Xbox Series S/X controller only

</details>

<details><summary>Example</summary>

```
800 REM Read Xbox Controller

890 RETURN
```

</details>
