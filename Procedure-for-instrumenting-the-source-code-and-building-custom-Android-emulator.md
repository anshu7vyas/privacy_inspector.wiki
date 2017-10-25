1. After completing the steps from [Instrumentation_tool](https://github.com/poojakanchan/instrumentation_tool) repository, download & paste the instrumentation_tool folder above inside the ```working_directory```.

2. Initialize environment

```
$ export ANDROID_HOME=<path to Working_Directory>
$ export CUSTOM_ASPECT_PATH=<path to Working_Directory>/instrumentation_tool/src
$ source build/envsetup.sh
$ lunch
```

3. Build the code

```
make showcommands
```

* To redirect logs to log file, run
```
$ make showcommands 2>&1 | tee log_file  
```
* To use multiple threads, run it with -j option as
```
$ make -j16
```

> Note: Building the source code from ground up may require 30-60 minutes depending on the system and resources allocated.


4. After build is successful, launch emulator using command:
```
$ emulator -partition-size 1024
```  
> Partition-size is in MB. Default emulator comes with internal memory of 32MB, which might pose problems while installing some apps that require greater space.

5. To see adb logs, use command:
```
$ adb logcat
```

