# JOY

**TYPE:** _USB BASIC_ [system statement](BASIC-Statement-and-Function-Types)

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

_**Note:** Simultaneous multiple presses generate a combination of their individual values._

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

<details><summary>Extended Hand Controller Functions</summary>

**TYPE:** _plusBASIC v0.24g_ [system functions](BASIC-Statement-and-Function-Types)

**FORMAT:** JOYx ( _argument_ )

Action: Returns a decoded hand controller result.
  - To read and decode the current controller state use argument `0`, `1`, or `2` as per the `JOY()` function.
  - To decode a previous `JOY()` pass in the negative of that result.

| Function | Description        | Notes
| :------: | ------------------ | ------
| `JOYD()` | Down               | _1_ _2_ _3_
| `JOYJ()` | Joystick direction | _1_ _3_ 
| `JOYK()` | Button id          | _1_
| `JOYL()` | Left               | _1_ _2_ _3_
| `JOYP()` | Thumbpad direction | _1_ 
| `JOYR()` | Right              | _1_ _2_ _3_
| `JOYU()` | Up                 | _1_ _2_ _3_

_1_ - Returns `0` if a direction and any buttons other than _1_ or _4_ are pressed at the same time.

_2_ - Returns `-1` if respective direction is pressed or `0` if not.
  - Diagonal presses result in the two corresponding directions returning `-1`.
  
_3_ - Compatible with both the hand controller and an Atari style joystick with the approriate interface.

**Button IDs and Thumpad and Joystick directions**

```
 +-----------------------+
 |  [ 1 ]  [ 2 ]  [ 3 ]  |
 |  [ 4 ]  [ 5 ]  [ 6 ]  |        +---------------------+
 |                       |        | [1]  6   7   8      |
 |       12 13  14       |        |       \  |  /       |
 |    11     |     15    |        |        \ | /        |
 |       \   |   /       |        |    5-----O-----1    |
 |  10    \  |  /   16   |        |        / | \        |
 |         \ | /         |        |       /  |  \       |
 |  9 -------*------- 1  |        |      4   |   2      |
 |         / | \         |        |          3          |
 |   8    /  |  \    2   |        +---------------------+
 |       /   |   \       |
 |     7     |    3      |
 |       6   5  4        |
 +-----------------------+
```

</details>

***
# JOY$

**TYPE:** _plusBASIC_ [system statement](BASIC-Statement-and-Function-Types)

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

 - _**Warning:** This code has not been tested._

```
800 REM Read Xbox Controller
810 JX$=JOY$(0)
820 LX=BYTE(JX$,1): 'Left Stick X
825 LY=BYTE(JX$,2): 'Left Stick Y
830 RX=BYTE(JX$,3): 'Right Stick X
835 RY=BYTE(JX$,4): 'Right Stick Y
840 LT=ASC(JX$,5):  'Right Stick X
845 RT=ASC(JX$,6):  'Right Stick Y
850 JB=WORD(JX$,7): 'Buttons
860 BA=BIT(JB,0):   'A button
861 BB=BIT(JB,1):   'B button
862 BX=BIT(JB,2):   'X button
863 BY=BIT(JB,3):   'Y button
864 BV=BIT(JB,4):   'View
865 BG=BIT(JB,5):   'Guide (Xbox)
866 BM=BIT(JB,6):   'Menu
867 LS=BIT(JB,7):   'Left Stick
870 LR=BIT(JB,8):   'Right stick
871 SL=BIT(JB,9):   'Left shoulder
872 SR=BIT(JB,10):  'Right shoulder button
873 DU=BIT(JB,11):  'D-pad up             
874 DD=BIT(JB,12):  'D-pad down           
875 DL=BIT(JB,13):  'D-pad left           
876 DR=BIT(JB,14):  'D-pad right          
877 BS=BIT(JB,15):  'Share<sup>*</sup>    
890 RETURN
```
</details>

<details><summary>Extended Bluetooth Controller Functions</summary>

**TYPE:** _plusBASIC v0.24e_ [system functions](BASIC-Statement-and-Function-Types)

**FORMAT:** JOYxx ( _argument_)

Action: Returns the state of the corresponding control on the wireless controller.
  - To read the current state of a control, use a numeric argument as per the `JOY$()` function.
  - To return the state of a control from a previous `JOY$()` call, pass in the string result of that call.
  - Any and all combinations of controls are reported as expected.

| Function  | Description               | Notes |
| :------: | -------------------------- | :---: |
| `JOYBA()` | A button                  |  _1_  |
| `JOYBB()` | B button                  |  _1_  |
| `JOYBG()` | Guide button              |  _1_  |
| `JOYBL()` | Left Shoulder button      |  _1_  |
| `JOYBM()` | Menu button               |  _1_  |
| `JOYBR()` | Right Shoulder button     |  _1_  |
| `JOYBS()` | Share button              |  _1_  |
| `JOYBT()` | Left Stick button         |  _1_  |
| `JOYBU()` | Right Stick button        |  _1_  |
| `JOYBV()` | View button               |  _1_  |
| `JOYBX()` | X button                  |  _1_  |
| `JOYBY()` | Y button                  |  _1_  |
| `JOYDD()` | D-pad Down                |  _1_  |
| `JOYDL()` | D-pad Left                |  _1_  |
| `JOYDR()` | D-pad Right               |  _1_  |
| `JOYDU()` | D-pad Up                  |  _1_  |
| `JOYLT()` | Left Trigger              |  _3_  |
| `JOYLX()` | Left Stick X              |  _2_  |
| `JOYLY()` | Left Stick Y              |  _2_  |
| `JOYRT()` | Right Trigger             |  _3_  |
| `JOYRX()` | Right Stick X             |  _2_  |
| `JOYRY()` | Right Stick Y             |  _2_  |

_1_ - Returns `-1` if respective buttom or d-pad direction is pressed, or `0` if not.
  - Diagonal presses on the d-pad result in the two corresponding directions returning `-1`.
  
_2_ - Returns an integer number in the range `-128` through `127`.

_3_ - Returns an integer number in the range `0` through `255`.

</details>
