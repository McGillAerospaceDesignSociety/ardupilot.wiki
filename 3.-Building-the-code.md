Official documentation is [here](https://github.com/ArduPilot/ardupilot/blob/master/BUILD.md)

Ardupilot uses the [Waf](https://waf.io/) build system. Waf is python based and has no dependency on additional software or libraries. It also does not rely on a code generator such as Makefiles. Waf is extensively documented in [The Waf Book](https://waf.io/book/)

## Preliminaries
When building Ardupilot, Waf must be called from the root directory of the source code. Following previous documentation, this directory will be C:\cygwin64\home\users\ardupilot. 

Open a Cygwin64 terminal and enter this directory to proceed to the next steps.

# Configure for hardware
When building Ardupilot, a configure step is necessary to select the autopilot board. Run the following command when building for Pixracer, for example.

        ./waf configure --board fmuv4

## Commonly used boards
To list all supported autopilots, run the following command

        ./waf list_boards

This section will list out some commonly used boards and their corresponding entry to the configure command.
* `sitl`: SITL simulator
* `Pixhawk1`: [Original Pixhawk with 2Mb flash](https://store.mrobotics.io/Genuine-PixHawk-Flight-Controller-p/mro-pixhawk1-minkit-mr.htm)
* `CubeBlack`: [Pixhawk 2.1 Cube](http://www.proficnc.com/content/13-pixhawk2)
* `mRoX21`: [AUAV/mRobotics X2.1](https://store.mrobotics.io/mRo-X2-1-Rev-2-p/mro-x2.1rv2-mr.htm)
* `Pixracer`: [mRobotics Pixracer](https://store.mrobotics.io/mRo-PixRacer-R15-Official-p/auav-pxrcr-r15-mr.htm)
* `Pixhawk4`: [Holybro Pixhawk 4](https://shop.holybro.com/pixhawk-4_p1089.html)
* `omnibusf4pro`: OmnibusF4 v5 and lower (through holes)
* `omnibusf4v4`: OmnibusF4 V6 (solder pads)
* `OmnibusNanoV6`: Omnibus Nano (20mm mounting pattern)
* `revo-mini`: OpenPilot Revolution Mini
* `KakuteF4`: HolyBro Kakute F4
* `KakuteF7`: HolyBro Kakute F7

# Build and upload
Run the following command to build ArduCopter

        ./waf copter

Similarly, `./waf plane` builds ArduPlane and `./waf rover` builds ArduRover. 

Build commands have a `--upload` option for uploading the binary to an autopilot. Run the following command

        ./waf copter --upload
 