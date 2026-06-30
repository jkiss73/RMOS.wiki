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
    - D64 package with BASIC Loader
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
