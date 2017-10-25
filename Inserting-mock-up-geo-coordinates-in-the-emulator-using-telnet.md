We can connect to the Emulator via Telnet. You then have an Emulator console that lets you enter certain data like geo fixes, network etc.

How to use the console is extensively explained in [Send emulator custom commands](https://developer.android.com/studio/run/emulator-console.html). To connect to the console open a command line and type, after running the emulator

```
telnet localhost 5554
```

You then can use the geo command to set a latitude, longitude and if needed altitude on the device that is passed to all programs using the GPS location provider. See the link above for further instructions.

The specific command to run in the console is:
```
geo fix <longitude value> <latitude value>
```

For example, the sample geo-coordinates provided goes as follows:

```
geo fix 34.93281 76.76571
```