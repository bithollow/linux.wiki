This assume you have installed a minimum Debian Wheezy, it suits for building kernel for Raspberry Pi Module A/A+/B/B+/Compute module

Install build dependentancies

```shell
$ sudo dpkg --add-architecture i386 
$ sudo apt-get update
$ sudo apt-get install libc6:i386
$ sudo apt-get install build-essential ncurses-dev ia32-libs bc 
```

Build

```shell
$ source $PATH_TO_TOOLS/setenv.sh
$ cd $LINUX_SRC
$ mkdir build
$ make ARCH=arm O=build bcmrpi_preempt_rt_defconfig
$ make ARCH=arm O=build CROSS_COMPILE=arm-linux-gnueabihf- j$CORE_NUM
```

Install modules and headers

```shell
$ make ARCH=arm O=build INSTALL_MOD_PATH=dist modules_install
$ make ARCH=arm O=build INSTALL_HDR_PATH=dist headers_install
$ find build/dist -name .install -delete -o -name ..install.cmd -delete
```
