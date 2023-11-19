# Aquarius DevStudio

Aquarius DevStudio provides a number of useful tools:

- File manager
- Text editor

Other tools will follow in the future.

## How to run

In BASIC type:

```
RUN "/aqds/aqds.aqx
```

This will get you in the file manager.

From here you can navigate with the cursor keys. Press the enter-key to change directories. On the bottom of the screen you see a list of F-keys with functions you can perform.

When you press F1 on a selected file the file will be run in BASIC.
When you press F4 on a selected file the text editor will launch.

## Text Editor

### Keyboard shortcuts

| Shortcut | Description                        |
| -------- | ---------------------------------- |
| CTRL-S   | Save file                          |
| CTRL-Q   | Quit editor                        |
| CTRL-C   | Copy selection to clipboard        |
| CTRL-X   | Cut selection to clipboard         |
| CTRL-V   | Paste clipboard to cursor location |

### Clipboard

Copied / cut text is written to a hidden file `/.editor-clipboard`. This way text can also be copy-pasted between files.

### Text selection

Text can be selected by holding shift and moving the cursor.
