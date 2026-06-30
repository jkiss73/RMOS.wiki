# Toolchain
 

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

