This assume you have installed a minimum Debian Wheezy

Install build dependentancies

    $ sudo dpkg --add-architecture i386 
    $ sudo apt-get update
    $ sudo apt-get install libc6:i386
    $ sudo apt-get install build-essential ncurses-dev ia32-libs bc 

Build

    $ source $PATH_TO_TOOLS/setenv.sh
    $ cd $LINUX_SRC
    $ mkdir build
    $ make ARCH=arm O=build bcmrpi_defconfig
    $ make ARCH=arm O=build menuconfig # enable full rt
    $ make ARCH=arm O=build CROSS_COMPILE=arm-linux-gnueabihf- j$CORE_NUM

Install modules and headers

    $ make ARCH=arm O=build INSTALL_MOD_PATH=dist modules_install
    $ make ARCH=arm O=build INSTALL_HDR_PATH=dist headers_install
    $ find build/dist -name .install -delete
    $ find build/dist -name ..install.cmd -delete
