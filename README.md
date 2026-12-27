# Kernel source for SM-J120H Android 9 ports

Linux 3.10.65 for Samsung Galaxy J1 2016 SM-J120H (SC7730SE), used in the
crDroid 9 and LineageOS 16.0 ports.

## Base
https://github.com/IKGapirov/android_kernel_samsung_j1x3g
commit 1d6fe9f9eb5a8ef8923206c376de7e6e672be1d8

## Changes (j120h-android9-kernel.patch)
Backports and fixes for Android 8/9: multi-device binder, SELinux extended
permissions, sdcardfs, Mali-400 ioctl changes, sc2331 Wi-Fi driver fix,
zram, earlysuspend and related changes.

## Build
Toolchain: AOSP arm-eabi-4.8
https://github.com/omnirom/android_prebuilts_gcc_linux-x86_arm_arm-eabi-4.8 (branch android-7.0)
Other toolchains tried (without asm goto) produced kernels that did not boot.

    git clone https://github.com/IKGapirov/android_kernel_samsung_j1x3g kernel
    cd kernel
    git checkout 1d6fe9f9eb5a8ef8923206c376de7e6e672be1d8
    git apply ../j120h-android9-kernel.patch
    cp ../j120h_a9_defconfig .config
    export ARCH=arm CROSS_COMPILE=/path/to/arm-eabi-4.8/bin/arm-eabi-
    H="HOSTCFLAGS=-O2 -std=gnu89 -fcommon"
    make "$H" oldconfig
    make "$H" -j4 zImage
    make "$H" modules_prepare
    make "$H" M=drivers/net/wireless/sc2331 CONFIG_SC2331=m modules   # sprdwl.ko

## License
GPL-2.0, same as the Linux kernel.
