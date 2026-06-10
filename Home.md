# **R**etro-**M**od **O**perating **S**ystem (RMOS) for 8bit Computers
 
**Table of Contents**\
[Project Status](#Project-Status)\
[Roadmap](#Roadmap)\
[Tool Chain](#Tool-Chain)\
[Building and Executing](#Building-and-Executing)\
[License](#License)\
[Resources](#Resources)


# Project Status

## Production (branch main)
|Status        |Version  |Release Date |Release Notes|
|--------------|---------|-------------|-------------|
|🟡|0.3.0    |          | |
|🟢|0.2.0    |06/07/2026| [Click](https://github.com/jkiss73/RMOS/releases/tag/release_0_2_0) |
|🟢|0.1.0    |09/01/2025| [Click](https://github.com/jkiss73/RMOS/releases/tag/release_0_1_0)|

🟢 Complete 🟡 In Progress 🔴 Not Started

# Roadmap
**Under Construction**

# Tool Chain
 

## TOOLCHAIN VERSION 0.1.0

Supported Build Host : Windows 10 or Windows 11
  Note: Building should also be successful under any of the Linux Distributions or Macs. Just hasn't been tested


Building and testing was performed on a Windows 10 machine using the below tools and versions. 


|Tool  |Version   | 
|------|----------|
|CC65  |01/28/2026 snapshot*|
|Bash  |    5.2|  
|Python |    3.13|
|GNU Make|    4.2|  
|VICE|    3.10|  
*Will not build if using earlier version

#Libc Runtime

[RM-lib| 0.1.0|


### Supporting 
           Release 0.2.0
               - libc-rt.lib   - CC65 Generic Runtime Library for RetroMod C64
               - GNU Makefile (Windows)
               - CC64 January 28 2026 snapshot for Windows
                         
            Visual Code 
                Extensions 
                    Makefile Tools 0.12.17
                    Draw.io Integration 1.9.0
                    VS64 2.6.2
                Task File 


Host development system: MS-Windows (10/11) , coming soon Linux (Ubuntu)  

# Building and Executing


## How to build

Currently only the C64 is supported. 

## Windows 10/11

### Building
Install the toolchain, add the directory to your   
Checkout the code
Change directory to the project and go into the "kernel" folder.
Type make. 

### Execute on VICE 
GTK3VICE-3.8-win64\bin\x64sc.exe -kernal kernel.bin

## Execute on Target

# License
The license for this project is the BSD 3-clause license. See the LICENSE file in the projects root directory.


# Resources
**Under Construction**