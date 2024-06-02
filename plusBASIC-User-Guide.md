***This PAGE is in ACTIVE development. Thank you for your patience as we balance coding with documentation.***
## Overview ##
In many 8-bit systems like the **Aquarius<sup>+</sup>**, the default language for interacting with and programming is **BASIC**. Developed in 1963 by John Kemeney and Thomas Kurtz as a "**B**eginner's **A**ll-purpose **S**ymbolic **I**nstruction **C**ode", BASIC was originally designed as an interactive mainframe timesharing language. It's commands are English-like, and the simplicity of the loops and branching elements are easy for new programmers to grasp.

The **Aquarius<sup>+</sup>** uses a modern implementation of the original Aquarius BASIC called **plusBASIC** with features from a variety of sources, including Extended BASIC, USB BASIC, MX BASIC, and GW-BASIC. The goal is to allow programs written for the original Aquarius to run, as-is, so that the legacy software will continue to function. Software that has been released for the Micro Expander / Aquarius MX should also run, as most of the commands are structured in the same way. It was developed by Curtis F. Kaylor beginning in July 2023 in response to the need to update the original USB BASIC 1.1 port (from the Aquarius Micro Expander / MX) to something that can intelligently use the new hardware features. Curtis' development of MX BASIC 2.0 made him the ideal candidate to expand the language for the **Aquarius<sup>+</sup>**. **plusBASIC** is a collection of commands from various sources, including Aquarius/MS BASIC, Extended BASIC, USB and MX BASIC, and others.

## Immediate vs. Program Modes ##
When interacting with a command-line based system like the **Aquarius<sup>+</sup>**, there are tasks that need to be done quickly, without writing a program to execute them. This is known as **Immediate Mode**, where commands are entered in a single line with no line numbers preceeding them. To begin we'll perform two tasks. The first is the `FRE(0)` command, which returns the amount of **FREe** RAM available for a BASIC program. It is just a number, so to show it on the screen, we have to tell the system to show it by using the `PRINT` command in front of it. Next is the command to list the contents of the current **DIRrectory** on the SD card, `DIR`. It already prints out the contents to the screen, so we don't have to add the `PRINT` command in front of it (in fact, the **Aquarius<sup>+</sup>** will complain if we do!). So, here are our two **immediate mode** commands:

**Immediate Mode Example**
```
PRINT FRE(0)
-32280
Ok
DIR
23-08-09 14:44 <DIR> demos
23-08-09 14:44 <DIR> games
23-08-09 14:44 <DIR> music
23-08-09 14:44 <DIR> roms
Ok
``` 
We could even string the two **immediate mode** commands together by using the `:` joining command...

**Immediate Mode Compound Statement Example**
```
PRINT FRE(0):DIR
-32274
23-08-09 14:44 <DIR> demos
23-08-09 14:44 <DIR> games
23-08-09 14:44 <DIR> music
23-08-09 14:44 <DIR> roms
Ok
``` 
This allows a small amount of sequential processing to be done in a single **immediate mode** command. Using **immediate mode** commands will become second nature to you, the more you interact with the **Aquarius<sup>+</sup>**. We'll cover more of **immediate mode** commands later, but for now you have a simple, direct way of interacting with the system.

Sometimes more logic or user interaction is needed, so a series of commands need to be chained together to complete the task along with looping, branching, or user input. This is known as **Program Mode**. In **program mode** commands are entered as a series of lines, each preceeded by a sequence of line numbers:

**Program Mode Example**
```
10 print fre(0)
20 dir
run
-32291
23-08-09 14:44 <DIR> demos
23-08-09 14:44 <DIR> games
23-08-09 14:44 <DIR> music
23-08-09 14:44 <DIR> roms
Ok
```
The above program does the same thing as the compound **immediate mode** commands, but it does so in one program that is easy to execute. Note that we use the **immediate mode** command `RUN` to make the program work. If we wanted to see the list of program commands, we would use the **immediate mode** command `LIST`. If we wanted to change any of the lines, we could retype or edit them, but that is a topic for later.

We could save this program for later use by entering the **immediate mode** command `SAVE "FRE-DIR.BAS"`, which would save this program to the current directory as a BASIC program file named "FRE-DIR.BAS". We could then use the **immediate mode** command `LOAD "FRE-DIR.BAS"` to put the program into memory, and then use the **immediate mode** command `RUN` to execute it, or we could combine the two commands into `RUN "FRE-DIR.BAS"` to load and run the program in one step.

