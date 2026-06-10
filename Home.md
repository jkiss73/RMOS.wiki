# **R**etro **M**od **O**perating **S**ystem (RMOS) for 8bit Computers
 
**Table of Contents**\
[Project Status](#Project-Status)\
[License](#License)\
[Development Roadmap](#Development-Roadmap)\
[Highlevel Design](#Highlevel-Design)\
[Development Tools](#Development-Tools)\
[Building and Executing](#Building-and-Executing)\
[Resources](#Resources)


# Project Status

**Under Construction**

## Production (branch main)
|Status        |Version  |Date      |Targets     |
|--------------|---------|----------|------------|
|🟡|0.3.0    |          |c64         |
|🟢|0.2.0    |06/07/2026|c64         |
|🟢|0.1.0    |09/01/2025|c64         |

|Color|Description|
|--------------|---------|
|🟢| Completed|
|🟡| In Progress|
|🔴 |Not Started|

🟢 Complete 🔴 Not Started

| Task | Status Code | Visual Indicator |
| :--- | --- | :---: |
| Feature A | `🟢 Done` | `#238636` |
| Feature B | `🟡 Pending` | `rgb(210, 153, 34)` |
| Feature C | `🔴 Failed` | `hsl(0, 85%, 60%)` |


## Boot Strap (Branch 0.1.x)
|System|ROM Tested|Windows Builds|Linux Builds|
|------|----------|--------------|------------|
|C64   |    No    |     Yes      |   No       |



# Project Overview



# License
The license for this project is the BSD 3-clause license. See the LICENSE file in the projects root directory.

# Development Roadmap
**Under Construction**

# Highlevel Design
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

# Resources
**Under Construction**