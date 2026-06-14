# **R**etro-**M**od **O**perating **S**ystem (RMOS) for 8bit Computers
 
**Table of Contents**\
[Project Status](#Project-Status)\
[Getting Started](#Getting-Started)\
[Roadmap](#Roadmap)\
[Tool Chain](#Tool-Chain)\
[Source & Build System](#Source-and-Build-System)\
[License](#License)\
[Resources](#Resources)

# Project Status

## Production (branch main)
|Status        |Version  |Release Date |Release Notes|
|--------------|---------|-------------|-------------|
|🟡|0.3.0    |Feb 2027  |
|🟢|0.2.0    |07/06/2026| [Click](https://github.com/jkiss73/RMOS/releases/tag/release_0_2_0) |
|🟢|0.1.0    |01/09/2025| [Click](https://github.com/jkiss73/RMOS/releases/tag/release_0_1_0)|

🟢 Complete 🟡 In Progress 🔴 Fully Planned, Not Started

# Roadmap

|Release| Planned Date|
|--------------|------------|
|v0.3.0|February 2027| 
|v0.4.0|TBD| 
|v0.5.0|TBD| 
|v0.6.0|TBD| 
|v0.7.0|TBD| 
|v0.8.0|TBD| 
|v0.9.0|TBD| 
|v2.0.0|TBD| 
|v3.0.0|TBD| 

## System Release 0.3.0

**Supported Targets: C64**

Objectives
*  Load kernel and shell from C64 Basic 2.0
*  Device manager and streaming buffers
*  C64 PAL monitor support 
*  Add printf and snprintf functions to libc
*  C64 ShellDOS ROM and cli processing
*  Add build distribution for C64 
*  CC65 Runtime Library for RMOS 65xx
*  Kernel binary log
*  Event Manager 

|Module| Planned Version  |Updated|
|--------------|---------|-------------|
|Kernel |0.3.0    |yes| 
|Build System|0.2.0    |Yes |
|Libc|0.2.0    | Yes |
|ShellOS|0.1.0    | Yes |
|Toolchain|0.1.0    | No|


### Updates for C64 target
    - Add supprt to Kernel and ShellOS images to be loaded from BASIC  
    - D64 Distribution for BASIC Loader
    - BASIC 2.0 loader for kernel and ShellOS 
    - Update Example ROM
    - PAL Support  
    - Default VIC2 text mode is PETASCII
    - Capture the RUNSTOP + CTRL keystroke for soft reboot 
    - Kernel init, Before jumping to INIT ($A000), check for header otherwise kernel task runs 
    = Console Driver improvements 
  
### Build System 0.2.0
    - Build CC65 RMOS Runtime Library, fork from official gitlab
    - Package Distribution build support added 
    - Create python tool to convert ROM to PRG, if something doesn't exist already under CC65

### LibC 0.2.0
    - Device Manager support for console input/output
    - Add hex support to printf
    - Create snprintf function
    - crt0 handler for context switching
    - crt0 to handle exit, Free task ID
    - Add header to crt0 for kernel init to recognize it's safe to jump.  

### ShellOS 0.1.0
    - Command Line Interface
    - List processes
    - kill processes
    - root directory list
    - enable/disable preemptive scheduler
    - change text mode 
    - read kernel binary log
 
### Kernel 0.3.0
    - Device Manager
    - buffer/stream in $C000 - %CFFF
    - Generate system defines to a assembly include and c header file 
    - Change io_memory.s into a header file, each c64 device is an included file
    - Event Manager   
    - System Configuration
             - Ex. Preemptive Sheduler Supported, Preemptive Schduler enabled, autoboot etc...
    - Handle BRK condition 
    - Have a jump location to start kernel from the basic bootloader  
    - Binary log 
    - Hardware Stack Manager (HWSM) - Dynamically allocates/deallocates hardware stack space to tasks. 


## System Release 0.4.0 - TBD

**Supported Targets: C64**

Objectives
*  C64 IEC Bus and Filesystem Support
*  ShellOS File Loader
*  Kernel CIA#2 Serial Drivers  (C64)
*  Kernel hard Timer support  
*  Kernel GPIO driver for CIA#2 (C64)
*  Kernel SID Sound Driver (C64)
*  Kernel Watch Dog Driver (C64)
*  Updates to Libc


## System Release 0.5.0 - TBD

**Supported Targets: C64, Ben Eater Boards**

Objectives
*  Add target support for Ben Eater 6502 project 
*  Kernel VIC-II driver update to support bitmap graphics 
*  Kernel Date/Time support (C64)
*  C64 Modem Driver 
*  Updates to LibC

## System Release 0.6.0 - TBD

**Supported Targets: C64, Ben Eater Boards, Vic20**

Objectives
*  Add target support for Vic20

## System Release 0.7.0 - TBD

**Supported Targets: C64, Ben Eater Boards, Vic20, C128**

Objectives
*  Add target support for the C128

## System Release 0.8.0 - Alpha Release - TBD

**Supported Targets: C64, Ben Eater Boards, Vic20, C128**

Objectives
*  TBD

## System Release 0.9.0 - Beta Release - TBD

**Supported Targets: C64, Ben Eater Boards, Vic20, C128**

Objectives
*  TBD



## Version 2.0.0   - Future
Objectives 
    - Dynamic loader, relocatable binary applications  

## Version 3.0.0   - Future 
Objectives 
    - Graphical User Interface




# Getting Started
For v0.2.x  
   1. Setup the development environment by installing the toolchain
   2. Download the RMOS source code
   3. Download CC65 C Runtime Library for RMOS and copy to the RMOS /lib directory
   4. Build the project
        - go to the top of the RMOS source directory and type 'make' 
        - to clean up after a build, this removes all binary files type 'make build-clean'
   5. Modifying the example user level C application 
        - source is located src/apps/example/c64/test.c
      

# Tool Chain
 

## Toolchain v0.1.0

Supported Build Host : Windows 10 or Windows 11
  Note: Building should also be successful under any of the Linux Distributions or Macs. Just hasn't been tested


Building and testing performed under Windows 10 using the below tools and versions. 

|Tool  |Version   | Windows Link |
|:------|----------| ----------|
|CC65  |01/28/2026 snapshot*| [Github](https://github.com/cc65/cc65)|
|CC65 C Runtime Library for RMOS C64|    0.1.0| TBD |
|Bash  |    5.2| [Come with Git package ](https://git-scm.com/install/windows) |
|Python |    3.13| [D/L Page ](https://www.python.org/downloads/windows/)|
|GNU Make|    4.4.x|  [Equation DL](https://www.equation.com/servlet/equation.cmd?fa=make)|
|VICE|    3.10| [VICE Home Page](https://vice-emu.sourceforge.io/)  |

*Will not build if using earlier version

# Tool Description

## CC65
 CC65 is a cross compiler for the 65xx processors which provides; assembler, c-compiler, linker and archiver. 

 CC65 is an opensource project which no longer provides released versions. However there are daily builds available from their github site. 

 * [cc65.github.io](https://cc65.github.io/doc/) CC65 documentation
 * [Github](https://github.com/cc65/cc65)  - For a link to the latest daily snapshot for either Linux or Windows see the README at the very bottom.  

## CC65 C Runtime Library for RMOS C64
  Currently the CC665 project does not include the RMOS C Runtime Library for any targets. For any RMOS C application to link this library is required.  Prebuilt libraries are provided at the official Retro-Mod project website until CC65 project includes them in their daily build/snapshots. 
 
## Bash
   Bash is required no matter the host operating system. Bash is part of the build system to simplify file management. 

   Bash doesn't come natively for MS Windows, however if you install Git for MS Windows, you have the option to install Bash.

## GNU Make
   Make executes the Makefiles located within the build system.  

## Python
   Python is used to generate source and header files during the build process. All python source is located under the /tools folder. 

## VICE
   VICE is a Commodore emulator.  It is used for virtual testing builds for the C64 target. Future targets include the VIC20 and C128.  

 * [VICE Home Page](https://vice-emu.sourceforge.io/)  

# Source and Build System

RMOS build system is included as part of the source distribution. Checkout the repository and install the toolchain and you have everything to build. 


**After checkout** the below is what the toplevel folder structure looks like. 

![Top Level Source](https://github.com/jkiss73/RMOS/blob/main/docs/images/src_toplevel.JPG)


**After a build** the below is what the toplevel folder structure looks like. 

![Top Level Source](https://github.com/jkiss73/RMOS/blob/main/docs/images/src_toplevel_afterbuild.JPG)

|Folder|Description|
|:------|----------|
|build| Created during a build, contains all generated binary files|
|config| Build configuration files, included by the Makefiles |
|docs| Project documentation and images|
|include| Public header & include files for C and assembly source|
|lib| Supporting libraries  ex. CC64 C Runtime Library|
|src| Source code for the project, ex. kernel, libraries, applications etc...|
|tools| Scripts used by the build system during a build|

|Files| Description|
|:------|----------|
|change.log| Release change containing update for the latest release|
|license.txt| Project license description |
|Makefile.mak| Main Makefile to build RMOS for all targets|


## Make System


## Windows 10/11

### Building

![Source Folder](https://github.com/jkiss73/RMOS/blob/main/docs/images/src_sourcedir.JPG)


### Execute on VICE 
GTK3VICE-3.8-win64\bin\x64sc.exe -kernal kernel.rom

## Execute on Target

# License
The license for this project is the BSD 3-clause license. See the LICENSE file in the projects root directory.


# Resources
**Under Construction**