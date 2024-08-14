# **Aquarius<sup>+</sup>** Wi-Fi

## Setting Up Wi-Fi

You can set up your Wi-Fi by running the settings program from the BASIC prompt:

```
RUN "esp:settings"
```

This will open the settings program. Here you can type `HELP` to see a listing of all available commands. To set up Wi-Fi use the `WIFI SET` command and follow the on-screen instructions. After configuring Wi-Fi via this command, you can use the `WIFI` command to see if your Wi-Fi is successfully connected and the configured network settings.

(Note: use `run "esp:settings.caq"` for older versions of the firmware, or `run "esp:terminal.caq"` for prototype units that have not been updated.)

## Hostname

The **Aquarius<sup>+</sup>** will register itself on your network using `aqplus` as hostname. Depending on your router this allows your **Aquarius<sup>+</sup>** to be found on the network using this name. If this isn't the case you might be able to use your router's configuration page to give your **Aquarius<sup>+</sup>** a fixed IP.

If you need to see your Wi-Fi status including the current IP address, use the `WIFI` command from the settings program.

## Wi-Fi Functions

### Updating the firmware of your **Aquarius<sup>+</sup>** via Wi-Fi from GitHub.

You can use the `updategh` command in the settings program to update the firmware of your **Aquarius<sup>+</sup>** over Wi-Fi directly from the [releases page](https://github.com/fvdhoef/aquarius-plus/releases) of the aquarius-plus GitHub repository.

When using this command the system will ask you to type in the release tag of the version that you want to install. **Note that this name is case-sensitive, so you need to type in the uppercase and lowercase letters exactly as GitHub shows them.**

The name of the tag can be found on the release page next to a little icon of a tag, for example:  
![tag example](https://github.com/fvdhoef/aquarius-plus/assets/48173585/fc216c69-f553-4d37-994b-5d3a7b36ad14)


### Time Synchronization

If you have already connected the **Aquarius<sup>+</sup>** to a WiFi, it will sync the time with an internet time service. This time is used to give newly created files a correct time and date. To edit the **Time Zone**, type `RUN "esp:settings"` and ENTER/RETURN, and then type `tzset` within Settings, followed by ENTER/RETURN, and follow the prompts to set your preferred **Time Zone**.

### File Server (WebDav)

The **Aquarius<sup>+</sup>** has an integrated file server implementing the WebDav protocol. This allows the contents of the SD card to be remotely accessed from your PC.

Depending on your operating system there are different possibilities of accessing the contents, for example:

- On macOS and Linux you can use a command line WebDav client called [cadaver](https://notroj.github.io/cadaver/).
- On Windows you can mount the **Aquarius<sup>+</sup>** via the Windows explorer as a network drive. As path you type `http://aqplus/`
- On macOS you can mount **Aquarius<sup>+</sup>** via Finder as a network drive. Use `CMD+K` in Finder to open the Connect to server dialog, here type `http://aqplus/` and click connect.

You can also upload and download files using [curl](https://curl.se), which is a command-line tool supporting many protocols.

For example, to upload a file from your PC to the root of the SD card of your **Aquarius<sup>+</sup>** use:

```
curl -T myfile.caq http://aqplus/
```

To download a file from the **Aquarius<sup>+</sup>** to your PC, you can type:

```
curl -O http://aqplus/myfile.caq
```

### Remote Typing

In addition the WebDav protocol the **Aquarius<sup>+</sup>** has another endpoint called `http://aqplus/keyboard`. You can do a HTTP POST request to this endpoint to remotely control the keyboard.

The easiest way to use this is to use curl.

For example:

```
printf '\x1E\nRUN"myfile.caq"\n' | curl --data-binary @- http://aqplus/keyboard
```

Special codes are:
| Code | Description |
| ------ | ------------------------- |
| `\n` | Newline (press ENTER key) |
| `\x1C` | Delay for 100ms |
| `\x1D` | Delay for 500ms |
| `\x1E` | Reset the Aquarius+ |

Combined with the file upload, you can use the remote typing feature to automatically compile/assmeble, upload and start your program from a script that you run while developing.

### Soft-Updating the System ROM

The **Aquarius<sup>+</sup>** has another endpoint called `http://aqplus/sysrom`. You can do a HTTP POST request to this endpoint to update the contents of the System ROM. The system is automatically reset after performing this action. This feature is useful for people working on developing the System ROM.

For example, too update the **Aquarius<sup>+</sup>** system ROM with a file on your PC called `my_new_sysrom.bin`:

```
curl --data-binary @aquarius.rom http://aqplus/sysrom
```

Note that this data will only stay in the system until the FPGA is reconfigured. The FPGA is reconfigured every time the ESP32 is booted (on power-on, or when using the `CTRL+SHIFT+ESC` key combination to request a reboot of the ESP32).
