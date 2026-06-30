**Under construction**

The Retro-Mod Operating System is made up of the below components. 

|Component|Short Description| 
|:------|----------| 
|Build System| Makefiles, scripts , toolchain, config files  |
|Kernel| The heart of the operating system   |
|ShellDOS| A commandline interface interacting with the kernel  |
|Applications | Applications for any of the supported targets  |
|Libraries| RMOS C Library and libraries specific to one or more of the supported targets |
|Test| Automated tests for the supported targets |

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