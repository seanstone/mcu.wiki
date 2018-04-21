# ARM Cortex-M Environment Setup -- MacOS

1. Install **Xcode**

2. Install **ARM GCC**,

    If you are using [Homebrew](https://brew.sh/),
    ```shell
    # to tap the repository
    $ brew tap osx-cross/arm
    # to install the toolchain
    $ brew install arm-gcc-bin
    ```
    
    If you are using [MacPorts](https://www.macports.org/),
    ```shell
    $ sudo port install arm-none-eabi-gcc
    ```
    
3. Install **OpenOCD**
    
    If you are using [Homebrew](https://brew.sh/),
    ```shell
    $ brew install open-ocd
    ```


    If you are using [MacPorts](https://www.macports.org/),
    ```shell
    $ sudo port install openocd
    ```
4. Install **Git**