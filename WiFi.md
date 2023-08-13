# Aquarius+ Wi-Fi

## Setting up

You can set up your Wi-Fi by running the settings program from the BASIC prompt:
```
RUN"esp:settings.caq"
```

This will open the settings program. Here you can type `HELP` to see a listing of all available commands. To set up Wi-Fi use the `WIFI SET` command and follow the on-screen instructions.

## Hostname

The Aquarius+ will register itself on your network using `aqplus` as hostname. Depending on your router this allows your Aquarius+ to be found on the network using this name. If this isn't the case you might be able to use your router's configuration page to give your Aquarius+ a fixed IP.

If you need to see your Wi-Fi status including the current IP address, use the `WIFI` command from the settings program.

## WiFi functions

### Time sync
The Aquarius+ will sync the time with an internet time service. This time is used to give newly created files a correct time and date. Currently there is no setting yet to configure the time zone.

### File server (WebDav)
The Aquarius+ has an integrated file server implementing the WebDav protocol. This allows the contents of the SD card to be remotely accessed from your PC. Depending on your operating system there are different possibilities of accessing the contents.

- On macOS and Linux you can use a command line WebDav client called [cadaver](https://notroj.github.io/cadaver/).
- On Windows you can mount the Aquarius+ via the Windows explorer as a network drive. As path you type `http://aqplus/`
- On macOS you can mount Aquarius+ via Finder as a network drive. Use Cmd-K in Finder to open the Connect to server dialog, here type `http://aqplus/` and click connect.

You can also upload and download files using [curl](https://curl.se), which is a command-line tool supporting many protocols.

For example, to upload a file from your PC to the root of the SD card of your Aquarius+ use:
```
curl -T myfile.caq http://aqplus/
```

To download a file from the Aquarius+ to your PC, you can type:
```
curl -O http://aqplus/myfile.caq
```


