<img src="https://github.com/jkiss73/RMOS/blob/main/docs/images/retro-mod-logo.png" width="300">

# **R**etro-**M**od **O**perating **S**ystem (RMOS) 
 
**Table of Contents**\
[Project Status](#Project-Status)\
[Testing the Release](#Testing-the-Release)\
[Building the Source](#Building-the-Source)\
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

# Testing the Release
You can burn the 0.2.0 release onto EPROMS/EEPROMS or test on VICE.

**Testing on VICE:**
   Example: "x64sc.exe -kernal kernel.rom -basic example.rom "

# Building the Source 
For release v0.2.x  
   1. Setup the development environment by installing the toolchain (v0.1.0)
               - Install Python, CC65, Bash, GNU Makefile 
               - Ensure the command line path include the folders where the GNU Makefile & Python binaries are located on your system. 
   2. Download the RMOS source code
         - Either using Git or download it directly from GitHub. 
   3. Download CC65 C Runtime Library for RMOS and copy to the RMOS /lib directory
   4. Update the toolchain config file with the path to the CC Compiler
        - TOOLCHAIN_PATH=C:\tools\CC65
   5. Build the project
        - Open Command line prompt and change directory to top of the RMOS source directory 
        - Under MS Windows, execute the Bash shell. 
        - Type 'make' 
        - Build ROM images are located under 'build\c64'
   6. Modifying the example user level C application 
        - source is located src/apps/example/c64/test.c
        - Go back to step 5 to rebuild your changes. 
   7. Modifying the kernel
        - source is located src/kernel
        - Go back to step 5 to rebuild your changes. 
   8. Clean up the build - removes all binary files 
              type 'make build-clean'
      
## Toolchain v0.1.0

Supported Build Host : Windows 10 or Windows 11
  Note: Building should also be successful under any of the Linux Distributions or Macs. Just hasn't been tested


Building and testing performed under Windows 10 using the below tools and versions. 

|Tool  |Version   | Windows Link |
|:------|----------| ----------|
|CC65  |01/28/2026 snapshot*| [Github](https://github.com/cc65/cc65)|
|CC65 C Runtime Library for RMOS C64|    0.1.0| [Included with RMOS 0.2.0](https://github.com/jkiss73/RMOS/releases/tag/release_0_2_0)|
|Bash  |    5.2| [Come with Git package ](https://git-scm.com/install/windows) |
|Python |    3.13| [D/L Page ](https://www.python.org/downloads/windows/)|
|GNU Make|    4.4.x|  [Equation DL](https://www.equation.com/servlet/equation.cmd?fa=make)|
|VICE|    3.10| [VICE Home Page](https://vice-emu.sourceforge.io/)  |

*Will not build if using earlier version

  The RMOS C Runtime library can be re-created by anyone who already has the CC65 installed. Simply reuse the existing c64.lib library and remove the crt0.o file. 
   1. Under the CC65/lib folder, find c64.lib and copy it to RMOS/lib directory. 
   2. Rename the file from c64.lib to libc-rt.lib
   3. Remove the crt0.o file from the library 
           type 'ar65 d libc-rt.lib crt0.o'

# License
The license for this project is the BSD 3-clause license. See the LICENSE file in the projects root directory.

# Resources
**Under Construction**