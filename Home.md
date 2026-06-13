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
|🟡|0.3.0    |          | |
|🟢|0.2.0    |07/06/2026| [Click](https://github.com/jkiss73/RMOS/releases/tag/release_0_2_0) |
|🟢|0.1.0    |01/09/2025| [Click](https://github.com/jkiss73/RMOS/releases/tag/release_0_1_0)|

🟢 Complete 🟡 In Progress 🔴 Not Started

# Roadmap
**Under Construction**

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