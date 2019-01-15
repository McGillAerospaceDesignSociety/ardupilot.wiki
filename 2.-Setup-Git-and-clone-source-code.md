The ArduPilot project uses **git** for source code management and
**GitHub** for source code hosting. To download and build the source
code, the developer must:

1.  Install a git client on your local computer. There are two options:
    
      - GUI Client
      - Command line in the Cygwin terminal

2.  Download a copy of the source code to your local computer

## Install Git Client

If the Cygwin installation had been done correctly, running Git at the Cygwin command line will already be enabled (note that *git* is one of the many packages selected during installation)

Cygwin command line will be the primary method of using Git discused below. Although a Github GUI client must be installed separately, its usage should be fairly intuitive.

## Cloning source code

Ardupilot source code is hosted on Github h
ere:[https://github.com/ArduPilot/ardupilot](url)

Clone refers to creating and downloading a local copy of the source code. This copy must be downloaded into the Cygwin file structure. The steps are as follows

1.  Open a new **Cygwin64 Terminal**

2.  Change directory to C:/cygwin64/home/user/, where user may be any account or username

3.  Run the command `git clone https://github.com/ArduPilot/ardupilot.git`

4.  Change directory to the newly created C:/cygwin64/home/user/ardupilot

5.  Run the command `git submodule update --init --recursive`

Submodules hold external code repositories that Ardupilot is dependent on, such as **ChibiOS**, the RTOS that Ardupilot uses, and **Waf**, the build system. Forgetting to update submodules is a common source of build failure.

When all 5 steps are done, the source code may now be built with waf.