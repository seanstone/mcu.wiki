# ARM Cortex-M Environment Setup -- Windows

[TOC]

## GNU ARM Toolchain

Download & Install [GNU ARM Toolchain](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)

## Drivers for the on-board debugger

### STM32 -- ST-Link

Download and install from the ST Website [here](http://www.st.com/en/development-tools/stsw-link009.html)

## MSYS2

Download & Install [MSYS2](https://www.msys2.org/):

![](https://i.imgur.com/HIVmNNy.png =400x)

## Change the system *PATH*

a. Type "path" in Windows search, and open __"Edit the system environment variables"__

![](https://i.imgur.com/SDR3JDc.png =350x)

b. Open __"Environment Variables"__

![](https://i.imgur.com/VjUTqxD.png)


c. Click on __"Path"__ and press __"Edit"__

![](https://i.imgur.com/ic7lIms.png =500x)

d. Add `C:\msys64\usr\bin` and `C:\msys64\mingw64\bin` and `C:\Program Files (x86)\GNU Tools ARM Embedded\7 2017-q4-major\bin`

![](https://i.imgur.com/EalA9Af.png =500x)

## GNU Utilities

Open the terminal, and
```shell
$ pacman -S make
```

## [__OpenOCD__](http://openocd.net/)

Open the terminal, and
```shell
$ pacman -S mingw-w64-x86_64-openocd
```

## Git

Download and install [Git for Windows](https://git-scm.com/download/win)