# Ardupilot Development Quickstart

This document provides an alternate set of instructions to setup a build environment for the ArduPilot flight control system. In contrast to the [Ardupilot's official documentation](http://ardupilot.org/dev/index.html#), this document is heavily condensed. 

Setting up a build environment for Ardupilot consists of four primary elements:

1. Setup Build Environment on Windows using Cygwin
2. Setup Git and obtain (*clone*) Arducopter source code
3. Build with waf and upload to autopilot hardware
4. Set up the Eclipse IDE

## Build Environment Setup

Official documentation for this step is at
[http://ardupilot.org/dev/docs/building-setup-windows-cygwin.html](url)

### Install Cygwin

Cygwin is an environment to allow programs in Linux or Unix-like systems
to be compiled and ran natively on Windows. Installation steps are as
follows.

1.  Go to [www.cygwin.com/install.html](url) and download the installer `setup-x86_64.exe`

2.  Open a command prompt and change directory to download location of `setup-x86_64.exe`, then run the following command
    
        setup-x86_64.exe -P autoconf,automake,ccache,gcc-g++,git,libtool,make,gawk,libexpat-devel,libxml2-devel,libxslt-devel,python2-devel,python2-future,python2-libxml2,python2-pip,procps-ng,gdb,ddd,zip
    
    This command specifies the entire list of packages to be installed, bypassing the need to individually lookup each package in the *Select Packages* dialog.

3.  Accept the all the prompts and default file locations. Click **Next** at the *Select Packages* dialog, then accept all remaining prompts and default options (including the additional dependencies)

4.  Select Finish to start downloading and installing the packages\[1\]

<!-- end list -->

## Additional setup in Cygwin

Two final setup steps are done from the **Cygwin Terminal**. This is a terminal application like Windows Command Prompt but admits Linux commands like `ls` or `grep`

1.  Open **Cygwin64 Terminal** then quit it to create initialisation files for the user in the Cygwin home directory.

2.  Open a new instance of **Cygwin64 Terminal**, run the following commands to install additional Python packages
    
        pip2 install empy
        pip2 install pyserial
        pip2 install pymavlink

## Install the GCC compiler

Installation steps are as follows

1.  Download the GCC Compiler’s installer from
    [firmware.ardupilot.org/Tools/STM32-tools](url) and run the
    installer

2.  Accept the license and default install location

3.  Accept the ssl certificate

4.  Before finishing the installation, check the option to **Add path to
    environment variable**

If step 4 is omitted, the path must be manually added to environment
variables. This is not straightforward. Otherwise, the compiler will be
unusable.