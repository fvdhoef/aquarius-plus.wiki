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

The Aquarius+ will sync the time with an internet type service. This time is used to give newly created files a correct time and date. Currently there is no setting yet to configure the time zone.



