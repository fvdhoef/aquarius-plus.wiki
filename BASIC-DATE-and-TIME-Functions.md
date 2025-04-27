# DATE$

**TYPE:** [_plusBASIC_ System function](BASIC-Statement-and-Function-Types)

**FORMAT:** DATE$

**Action:** Returns a string containing the current date.
 - The returned string is in the format "YYYYMMDD" (four digit year, two digit month, and two digit day of month).

<details><summary>Examples</summary>

```
PRINT DATE$ `
```
> Prints the current date.
```
PRINT RIGHT$(DATE$,6_ `
> Prints the current date in "YYMMDD" format.
```
</details>

***
# TIME$

**TYPE:** [_plusBASIC_ System function](BASIC-Statement-and-Function-Types)

**FORMAT:** TIME$

**Action:** Returns a string containing the current time.
 - The returned string is in the format "HHmmss" (two digit hour in the range 0 - 23, two digit minute, and two digit second).

<details><summary>Examples</summary>

```
PRINT TIME$
```
> Prints the current time.

```
PRINT LEFT$(DATE$,4)
```
> Prints the current year and month in "YYMM" format.

</details>

***
# DATETIME$

**TYPE:** [_plusBASIC_ System function](BASIC-Statement-and-Function-Types)

**FORMAT:** DATETIME$ 

**Action:** Returns a string containing the current date and time.
 - The returned string is in the format "YYYYMMDDHHmmss".
 - DATETIME$ is equivalent to DATE$+TIME$

<details><summary>Examples</summary>

```
PRINT DATETIME$
```

> Prints the current date and time.

</details>

***
# TIMER

**TYPE:** [_plusBASIC_ systen pseudovariable](BASIC-Statement-and-Function-Types)

**FORMAT:** TIMER = _count_

**Action:** Sets and starts the countdown timer.
  - _count_ is a number in the range 0 through 16,777,215.
    - Setting the timer to non-zero number starts the countdown.
    - Setting the timer to zero stops the timer.
  - The timer counts down in **[jiffies](https://en.wikipedia.org/wiki/Jiffy_(time))**, each jiffy being 1/60th second. 
    - When the count reaches 0, it stops.

<details><summary>Advanced</summary>
  - The timer is interrupt driven.
    - While the timer is running, it is decremented each VBLANK interrupt.
    - Starting the timer enables interrupts.
    - When the timer stops and no other interrupt routines are active, interrupts are disabled.
    - If a process disables interrupts, the timer will be paused until interrupts are reenabled.
</details>

<details><summary>Examples</summary>
```
TIMER = 300
```
> Starts the countdown timer at 5 seconds.

```
TIMER = 0
```
> Stops the countdown timer.

</details>

***
**FORMAT:** TIMER

**Action:** Returns the current timer count.

<details><summary>Examples</summary>

```
PRINT TIMER
```
> Displays the current timer count.

```
10 IF TIMER THEN GOTO 10
```
> Loops until timer reaches 0.

</details>