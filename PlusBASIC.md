# Intro to PlusBASIC Programming
The **Aquarius<sup>+</sup>** uses a modern implementation of the original Aquarius BASIC called **PlusBASIC** with features from a variety of sources, including Extended BASIC, USB BASIC, MX BASIC, and GW-BASIC. The goal is to allow programs written for the original Aquarius to run, as-is, so that the legacy software will continue to function. Software that has been released for the Micro Expander / Aquarius MX should also run, as most of the commands are structured in the same way.

## Comparing Legacy BASIC Commands to PlusBASIC ##
To fully unlock the capabilities of the **Aquarius<sup>+</sup>**, particularly those dealing with the advanced graphics and sound capabilities, commands from the earlier BASIC environments have to either be extended or new commands have to be added. For example, in Aquarius Extended BASIC (and MX BASIC), the command to draw a line diagonally from the upper left corner to the lower right corner of the screen would look like this:

```
10 CLS
20 LINE (0,0)-(79,71)
```
