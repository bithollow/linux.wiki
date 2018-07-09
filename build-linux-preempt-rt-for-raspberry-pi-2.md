This assume you have installed a minimum Debian Wheezy, it suits for Raspberry Pi 2 Model B

Refer [create minimal debian rootfs](https://github.com/bithollow/docs/wiki/create-minimal-debian-rootfs) to create a cross compiling rootfs. Use qemu chroot so RPI cross compile toolchain is not required.

Install build dependentancies

```shell
$ sudo dpkg --add-architectrue armhf
$ sudo apt-get update
$ sudo apt-get install build-essential crossbuild-essential-armhf pkg-config:armhf libncurses5-dev ncurses-dev bc file tree gawk
```
Clean - Skip this step when your first build

```shell
$ cd $LINUX_SRC
$ make ARCH=arm O=build mrproper -j4
```
Build

```shell
$ sudo chroot cross-compile-rootfs
$ cd $LINUX_SRC
$ mkdir build
$ make ARCH=arm O=build bcm2709_preempt_rt_defconfig
$ make ARCH=arm O=build -j$CORE_NUM
```

Install modules and headers

```shell
$ make ARCH=arm O=build INSTALL_MOD_PATH=dist modules_install
$ make ARCH=arm O=build INSTALL_HDR_PATH=dist headers_install
$ find build/dist -name .install -delete -o -name ..install.cmd -delete
```