<img src="https://github.com/jkiss73/RMOS/blob/main/docs/images/retro-mod-logo.png" width="300">

# **R**etro-**M**od **O**perating **S**ystem (RMOS) 


 
**Table of Contents**\
[Project Status](#Project-Status)\
[Getting Started](#Getting-Started)\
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



# License
The license for this project is the BSD 3-clause license. See the LICENSE file in the projects root directory.


# Resources
**Under Construction**