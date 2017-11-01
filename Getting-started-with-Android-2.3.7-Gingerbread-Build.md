Building and running Android 2.3.7 requires the freely available Linux distribution Ubuntu. It is recommended to use the desktop version of **Ubuntu 10.04 LTS (64-bit)**, a.k.a, **Lucid Lynx**. Building Gingerbread on Ubuntu 12.04 LTS, 14.04 LTS and 15.04 was not successful because the versions of tools required for building Gingerbread were updated in these versions of OS.

The following steps explain how to install **Ubuntu 10.04 Lucid Lynx** as Guest OS in **VirtualBox** with recommended/preferred settings: 
1.	Download VirtualBox for your platform.
2.	Download Ubuntu 10.04 LTS Lucid Lynx (64-bit).
3.	Launch VirtualBox
4.	Select: Machine > New...
5.	Type a name for the machine. Select "Linux" for Operating System. Select "Ubuntu (64 bit)" for Version.
6.	The recommended RAM size for building Android Source is 16GB. Minimal requirement is 8GB.
7.	Create a new Virtual Hard Disk. Select "Dynamically allocated". Type the name you gave for machine for Location. Select at least 200GB of disk space. More, if you want to use ccache (Ccache acts as a compiler cache that can be used to speed up rebuilds.), but it is optional.
8.	Click "Finish" to exit the new virtual machine wizard.
9.	On the main screen, click on Settings > Storage. Select "Empty" underneath of "Controller: IDE". Click on the CD icon on the right side of the screen and select "Choose a virtual CD/DVD disk file..."
10.	Select the downloaded Ubuntu ISO image.
11.	Click on "Start" (the green right arrow) to start this virtual machine.
12.	All the following instructions refer to the Ubuntu installation process. Select "Install Ubuntu".
13.	Select your preferred settings (Language, time zone, keyboard layout).
14.	In the disk partitioner, select Specify partitions manually (2nd option). 
15.	Recommended:
	- Swap: 16GB (Source: http://source.android.com/source/requirements.html)
	- root/: 25GB 
	- /home: 200GB (or more, according to need)
16.	You can choose the first option (Erase the entire disk), but then you wouldn’t be able to give more space to swap).
17.	In the following dialog, Ubuntu asks some details about the first login.
18.	Confirm settings and let Ubuntu install itself. This will take a while. At the end click on "Restart now".
19.	When Ubuntu reboots, it will tell you to remove the disk. At this point simply exit VirtualBox (power-off option).
20.	Restart VirtualBox. Unmount the CD/DVD ROM. Restart Ubuntu.
21.	Once Ubuntu has finished rebooting, in VirtualBox select Devices > Install Guest Additions. You should see a CD icon on the Ubuntu desktop.
22.	In Ubuntu, the auto-runner should automatically run the installation script for the guest additions.
23.	Shutdown Ubuntu. Unmount the CD/DVD ROM. Reboot Ubuntu. You have now completed the Ubuntu installation.
	
The following steps explain how to build and run Android 2.3.7 build on Ubuntu 10.04 LTS. **The instructions are similar to the Official Android source documentation but are tailored to build Android Gingerbread 2.3.7_r1 specifically on Ubuntu 10.04 LTS**:

1.	Establishing a build environment:
This section describes how to set up your local work environment to build the Android source files:

	1.1 Installing the JDK:
	Gingerbread requires the OpenJDK6. 

```	
$ sudo apt-get update
$ sudo apt-get install openjdk-6-jdk
```

Update the default Java version - optional
Optionally, if you have more than one versions of Java, we can update the default Java version by running:

```
$ sudo update-alternatives --config java
$ sudo update-alternatives --config javac
$ sudo update-alternatives --config javap
```

If, during a build, you encounter version errors for Java, set its path as described in the Wrong Java Version section.

1.2 Installing required packages (Ubuntu 10.04 -- 11.10)
Building on Ubuntu 10.04 is useful for building older releases of AOSP.

Installing git on Ubuntu 10.04 LTS is a challenge as git is not readily available to install on Ubuntu 10.04 LTS. The workaround to this problem is as follows:

We first install git-core instead of git:

```
$ sudo apt-get install git-core gnupg flex bison gperf build-essential \
 zip curl zlib1g-dev libc6-dev lib32ncurses5-dev ia32-libs \
 x11proto-core-dev libx11-dev lib32readline5-dev lib32z-dev \
 libgl1-mesa-dev g++-multilib mingw32 tofrodos python-markdown \
 libxml2-utils xsltproc
```

But since building Android from source requires git version 1.7 or newer, we need to update git which can be done as follows:

```
$ sudo apt-get install python-software-properties 
$ sudo add-apt-repository ppa:git-core/ppa 
$ sudo apt-get update 
$ sudo apt-get install git
```

This will install the latest stable git version. The Ubuntu's repository has the oldest one.

On Ubuntu 10.10:

```
$ sudo ln -s /usr/lib32/mesa/libGL.so.1 /usr/lib32/mesa/libGL.so
```

2.	Downloading the Source:
The Android source tree is located in a Git repository hosted by Google. The Git repository includes metadata for the Android source, including those related to changes to the source and the date they were made. This document describes how to download the source tree for Android 2.3.7 build.

2.1 Installing Repo:
Repo is a tool that makes it easier to work with Git in the context of Android.
	
To install Repo:
1.	Make sure you have a ```bin/``` directory in your home directory and that it is included in your path:
```
$ mkdir ~/bin
$ PATH=~/bin:$PATH
```

2.   Download the Repo tool and ensure that it is executable:
```
$ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
$ chmod a+x ~/bin/repo
```

2.2 Initializing a repo client:
After installing Repo, set up your client to access the Android source repository:
1.	Create an empty directory to hold your working files. Give it any name you like:
```
$ mkdir WORKING_DIRECTORY
$ cd WORKING_DIRECTORY
```

2. Configure git with your real name and email address. The name that you provide here will show up in attributions for your code submissions.
```
$ git config --global user.name "Your Name"
$ git config --global user.email "you@example.com"
```

3. 	Run repo init to bring down the latest version of Repo with all its most recent bug fixes. You must specify a URL for the manifest, which specifies where the various repositories included in the Android source will be placed within your working directory.
To check out a branch other than "master", specify it with -b. For a list of branches, see Source Code Tags and Builds. We use branch ```2.3.7_r1```.
```
$ repo init -u https://android.googlesource.com/platform/manifest -b android-2.3.7_r1
```

A successful initialization will end with a message stating that Repo is initialized in your working directory. Your client directory should now contain a ```.repo``` directory where files such as the manifest will be kept.

2.3 Downloading the Android Source Tree:
To pull down the Android source tree to your working directory from the repositories as specified in the default manifest, run
```
$ repo sync
```
The Android source files will be located in your working directory under their project names. The initial sync operation will take an hour or more to complete. For more information about repo sync and other Repo commands, see the Developing section.
You can also use:
```
$ repo sync -f
```
to make sure that the repo gets synced, else you might encounter sync fails due to some projects not being able to download.

3. Building the system:
The following instructions to build the Android source tree apply to all branches, including master. The basic sequence of build commands is as follows:

3.1 Set-up environment:
Initialize the environment with the ```envsetup.sh``` script. Note that replacing source with . (a single dot) saves a few characters, and the short form is more commonly used in documentation.
```
$ source build/envsetup.sh
OR
$ . build/envsetup.sh
```
3.2 Choose a target:
Choose which target to build with ```lunch```. The exact configuration can be passed as an argument. For example, the following command:
```
$ lunch generic-eng
```
refers to a complete build for the emulator, with all debugging enabled.

All build targets take the form ```BUILD-BUILDTYPE```, where the ```BUILD``` is a codename referring to the particular feature combination.
The BUILD TYPE is one of the following:
Build type
Use
user
limited access; suited for production
userdebug
like "user" but with root access and debuggability; preferred for debugging
eng
development configuration with additional debugging tools


If run with no arguments lunch will prompt you to choose a target from the menu. For Android 2.3.7_r1, see the screenshot:
Select ```generic-eng``` build and press ENTER.

3.3  Build the code:
Build everything with make. GNU make can handle parallel tasks with a -jN argument, and it's common to use a number of tasks N that's between 1 and 2 times the number of hardware threads on the computer being used for the build. For example, on a dual-E5520 machine (2 CPUs, 4 cores per CPU, 2 threads per core), the fastest builds are made with commands between ```make -j16``` and ```make -j32```.
```
$ make -j4
```
3.4  Run It on emulator!
```
$ emulator
```