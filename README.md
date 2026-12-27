# Kernel source for SM-J120H Android 9 ports

Linux 3.10.65 for Samsung Galaxy J1 2016 SM-J120H (SC7730SE), used in the
crDroid 9 and LineageOS 16.0 ports.

## Base
Full kernel tree. It starts from
https://github.com/IKGapirov/android_kernel_samsung_j1x3g
commit 1d6fe9f9eb5a8ef8923206c376de7e6e672be1d8, imported unmodified.
The commit after the import holds all the changes for Android 9.

## Changes
Backports and fixes for Android 8/9: multi-device binder, SELinux extended
permissions, sdcardfs, Mali-400 ioctl changes, sc2331 Wi-Fi driver fix,
zram, earlysuspend and related changes.

## Build
Toolchain: AOSP arm-eabi-4.8
https://github.com/omnirom/android_prebuilts_gcc_linux-x86_arm_arm-eabi-4.8 (branch android-7.0)
Other toolchains tried (without asm goto) produced kernels that did not boot.

    git clone --depth 1 https://github.com/fffggg321/j120h-android9-kernel kernel
    cd kernel
    export ARCH=arm CROSS_COMPILE=/path/to/arm-eabi-4.8/bin/arm-eabi-
    H="HOSTCFLAGS=-O2 -std=gnu89 -fcommon"
    make "$H" j120h_a9_defconfig
    make "$H" -j4 zImage
    make "$H" modules_prepare
    make "$H" M=drivers/net/wireless/sc2331 CONFIG_SC2331=m modules   # sprdwl.ko

## License
GPL-2.0, same as the Linux kernel.

---

Original README of the base tree:

# Unofficial Kernel tree for Samsung Galaxy SM-J120H/DS Galaxy J1 (2016) [modified for Lineage]
![Spreadtrum SC9830](http://proshivkis.ru/cpu/spreadtrum-sc9830.jpg "Samsung Galaxy J1 Duos")
###################################################################################################
HOW TO BUILD Unofficial Kernel for SM-J120H/DS [modified for Lineage]                                     

1. How to Build
	- get Toolchain
	download and install arm-eabi-4.8 or other toolchain for ARM EABI.              
	Extract kernel source and move into the top directory.
	Change path in build.sh or Makefile file to your toolchain.
	
	$ ./build.sh
	or
	$ make lineage_j1x3g_defconfig                                                    
	$ make -jx


2. Output files
	- Kernel : Kernel/arch/arm/boot/zImage
	- module : Kernel/drivers/*/*.ko

3. How to Clean	
    	$ make clean
                                                                                   
###################################################################################################
