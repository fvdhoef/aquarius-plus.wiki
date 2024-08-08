***This PAGE is in ACTIVE development.***
## Introduction ##
When a new tool or technology is introduced, the intended user must be shown the proper methods of using it if they are expected to establish proficiency or (eventually) mastery. Tools without such training quickly gather dust (or rust) in favor of older, more familiar ones, even if an exponential increase in work efficiency could be achieved.

In the late 1970s when personal home computers were introduced and became affordable to own and simple to use, it was customary to include a printed introductory "User Guide" with them. These manuals were usually concisely organized, written, and illustrated so that all levels of users could learn how to operate this new portal of fun and productivity. Examples of processes, commands, and programs were listed in easy-to-read (and easy-to-type) text, and accompanying narrative explanations gave new users the confidence to experiment without the fear of breaking something, irreparably.

While not (currently) delivered in printed form with the **Aquarius<sup>+</sup>** computer, this manual, the **plusBASIC User Guide**, is intended to serve those same purposes.

## A Brief History of the Aquarius Computer ##
*(I will be brief. I promise.)*

In late 1981, Radofin Electronics in partnership with ASTEC developed a set of Z80-based computer systems targeted at the home computer market. The entry-level **CHECKERS** prototype featured a chicklet keyboard, 2k of RAM, character-based color graphics, and the ability to add features and software via an expansion port. The more advanced **CHESS** prototype featured a mechanical keyboard and built-in Extended BASIC, and was originally designed to have higher quality RGB video out, programmable graphics, and more RAM, but those features were later removed.

Radofin 

Since the **Aquarius** platform was abandoned by Mattel in 1984, and then by Radofin in 1990, it is an open environment for both hardware and software, just waiting to be explored.

By contrast, the **Aquarius<sup>+</sup>** was designed in 2022 to overcome the limitations of the original platform:
* Modern, flexible video solution that supports bitmapped graphics, sprites, and tiles, delivered through clean VGA output
* Dual AY sound chips (virtual) for six sound voices
* 512kb of paged RAM in four 16k banks
* Reworked SYSROM and programmable CHARROM
* Integrated SD card and commands (remove dependency on cassette loading)
* WiFi connectivity
* Bluetooth connectivity for modern game controllers
* Backward compatibility with existing Aquarius hardware and software

## BASIC and plusBASIC ##
In many personal home computer systems like the original **Mattel Aquarius**, the default language for interacting with and programming is **BASIC**. Developed in 1963 by John Kemeney and Thomas Kurtz as a "**B**eginner's **A**ll-purpose **S**ymbolic **I**nstruction **C**ode", **BASIC** was originally designed as an interactive mainframe timesharing language. It's commands are English-like, and the simplicity of the loops and branching elements are easy for new programmers to grasp.

The **Aquarius<sup>+</sup>** uses an expansion of the original Aquarius BASIC called **plusBASIC**, a collection of commands and functions from various sources, including Aquarius/MS BASIC, Extended BASIC, USB and MX BASIC, and others. The first goal was to establish consistency across keywords, syntax, and objects so that familiarity in one area of development will lend itself naturally to learning another. The second goal was to allow programs written for the original Aquarius to run, as-is, so that the legacy software will continue to function. **MX BASIC** was developed by Curtis F. Kaylor beginning in July 2022 in response to the need to update the original USB BASIC 1.1 port (from the Aquarius Micro Expander / MX) to something that could intelligently use the new hardware features. Curtis' development of MX BASIC 2.0 made him the ideal candidate to expand the BASIC language to include features added to the **Aquarius<sup>+</sup>**.

Like many other early implementations of BASIC, **plusBASIC** organizes its **code** (instructions for the computer to perform) using **line numbers**. These are just numbers (positive integers between 1 and 65529) added to the beginning of each line of **code** that allow the **Aquarius<sup>+</sup>** to sort and later execute the instructions in the order intended by the programmer. In more modern programming languages (including newer versions of BASIC), **line numbers** are no longer used, rather, sections of code are organized in paragraph **blocks** that are prioritized, interpreted, and executed using combinations of indented text, parenthesis, brackets, and special punctuation.

**Line numbers** are typically assigned by the programmer at intervals of 10, 100, or 1000. This allows extra "room" between lines to add additional code without having to completely **refactor** (renumber) the program instructions. The programmer is also free to type in lines of **code** out-of-order, allowing them to add new instructions in earlier sections of the program even after parts closer to the end are finished. The computer will know to sort them by **line number** even if line 100 is typed into the system AFTER line 500. 

**plusBASIC** **code** can written and reviewed on both **Aquarius<sup>+</sup>** hardware and emulators in **Immediate Mode** by typing in the instructions character-by-character (using BKSP/DELETE to fix mistakes) via the keyboard, starting with a **line number** and a SPACE, continuing with one or more **plusBASIC** instructions (each separated by a COLON), and completed by pressing the RETURN/ENTER key. Since the line of text started with a **line number**, it is considered to be part of a program, and the computer saves it to memory, sorting it among the other lines by the line number.

If a **plusBASIC** instruction is typed in **Immediate Mode** without a preceding **line number**, the computer executes the instructions **immediately** without saving them to memory. Commands issued in **Immediate Mode** without line numbers DO modify variables, objects, and memory locations, but they are not SAVED as part of the program.

While editing in **Immediate Mode** is useful for troubleshooting and testing, a better practice is to use a text editor to modify and arrange the **plusBASIC** code. The **Aquarius<sup>+</sup>** has an included text editor, **AQDS** (**AQ**uarius **D**evelopment **S**ystem) that allows more effective editing of a program than the **Immediate Mode** method. Like many text editors and word processors, it uses cursor keys for navigation and allows selection of blocks of text for copying and pasting elsewhere in the document. **Line numbers** are still needed for each line of instructions with colons separating "phrases", **but the programmer must manually sort them by line number**, otherwise any line number lower than a previously higher one will discontinue loading of the file. There are Python utilities that can automatically renumber a file, but this can't be done on **Aquarius<sup>+</sup>** hardware.

The best approach is to use a Windows, MacOS, or Linux-based text editor to create and modify the files, but the code has to be transferred between the PC and the **Aquarius<sup>+</sup>** environment, either via the SD Card or a network connection when using **Aquarius<sup>+</sup>** hardware, or most commonly directly editing files in the AquariusPlusDisk directory for the emulator so that edits can be saved and tested quickly.

By default, **plusBASIC** saves programs in a "tokenized" format when using the `SAVE "filename"` command. The tokenized format is only partially legible in a text editor, with line numbers and keywords replaced with odd characters (byte values), making the file uneditable. If the `SAVE "filename", ASC` command is used, **plusBASIC** saves the program as clear text ASCII, fully editable in a text editor. The default `SAVE` command can be set to always save in ASCII format if the command `SET SAVE ASC ON` is executed. This instruction can also be saved into the **autoexec** file to run at start-up and default the system to perform ASCII saves, even without using the `,ASC` parameter. This effect can be reversed with the command `SET SAVE ASC OFF`. Note that ASCII text files take slightly longer for **plusBASIC** to execute as they must first be tokenized within memory. The default tokenized format (commonly using the .BAQ extension) is faster, but again is not editable in a text editor.