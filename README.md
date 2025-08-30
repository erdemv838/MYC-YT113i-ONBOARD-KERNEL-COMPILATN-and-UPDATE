# ONBOARD KERNEL COMPILATN and UPDATE
This document has been prepared based on MYIR’s official documentation for the T113-i platform. \
MYIR: https://en.myir.cn/T113/76.html \
FOR FILE: support@demsay.com

## 1) Get the kernel source code
Copy 04_Source/YT113X-buildroot-T1-5.4.61-X.X.X.tar.bz to your work directory, unzip it, and check the files.
```sh
PC$ cd $HOME/T113X
PC$ $HOME/T113X$ tar -jxf YT113X-buildroot-T1-5.4.61-X.X.X.tar.bz
PC$ $HOME/T113X$ cd T113Xauto-t113x-linux/kernel
PC$ $HOME/T113X/T113Xauto-t113x-linux/kernel$ tree -L 1
.
└── linux-5.4
```
## 2) Modify kernel configuration

**Loading compilation chain**
```sh
PC$: export PATH=$PATH:/opt/gcc-linaro-5.3.1-2016.05-x86_64_arm-linux-gnueabi/bin
```
**Go to the kernel directory**
```sh
PC$: cd $HOME/T113X/T113Xauto-t113x-linux/kernel/linux-5.4$
```
**Load defconfig configuration**
MYD-YT113-I
```sh
full：
PC$: $HOME/T113X/auto-t113x-linux/kernel/linux-5.4$ make myd_yt113i_emmc_full_defconfig

core：
PC$ $HOME/T113X/auto-t113x-linux/kernel/linux-5.4$ make myd_yt113i_emmc_core_defconfig
```
Note: After loading the relevant defconfig file, a temporary .config file will be created in the current directory. Make a copy of this file in directory A and name it 1.con, as you will need it in the kernel configuration screen.

**Open the kernel configuration screen**
```sh
PC$: $HOME/T113X/T113Xauto-t113x-linux/kernel/linux-5.4$ make ARCH=arm menuconfig
```
In the kernel configuration, add or modify options (e.g., System V IPC). Press y to enable, n to cancel, or m to build as a module.

All defconfig files for the MYD-YT113X kernel are in the following directory
```sh
PC$: $HOME/T113X/auto-t113x-linux/kernel/linux-5.4/arch/arm/configs$
```

Go back to the top-level directory of the SDK source code and execute the
following commands to select the configuration, compile, and package images
```sh
PC$: cd $HOME/T113X/T113Xauto-t113x-linux$
PC$: $HOME/T113X/T113Xauto-t113x-linux$ ./build.sh config
（Same configuration as step 1 of section 3.4）
PC$: $HOME/T113X/T113Xauto-t113x-linux$ ./build.sh kernel
PC$: $HOME/T113X/T113Xauto-t113x-linux$ ./build.sh pack
```
Find boot.fex in $HOME/T113X/auto-t113x-linux/out/pack_out, copy it to a USB drive, insert it into the board, and run the command to update the kernel separately.
```sh
root@myd-yt113-i:~# dd if=/mnt/usb/sda1/boot.fex of=/dev/mmcblk0p4
41200+0 records in
41200+0 records out
21094400 bytes (21 MB, 20 MiB) copied, 3.51428 s, 6.0 MB/s
```

## 3) Update the device tree

The board-level dts files and the dts files used by U-Boot are located in the
$HOME/T113X/T113Xauto-t113x-linux/device/config/chips/t113_i/configs/myir-image-yt113i-full directory (taking the eMMC full image configuration as an example).

```sh
PC$: cd $HOME/T113X/T113Xauto-t113x-linux/device/config/chips/t113_i/configs/
myir-image-yt113i-full$ tree -L 1
.
├── board.dts
├── bsp
├── linux-5.4
├── longan
├── sys_config.fex
└── uboot-board.dts
```
After modifying the device tree, go back to the top-level directory of the SDK
source code and execute the following commands to compile and package the
image.
```sh
PC$: cd $HOME/T113X/T113Xauto-t113x-linux$
PC$: $HOME/T113X/T113Xauto-t113x-linux$ ./build.sh kernel
PC$: $HOME/T113X/T113Xauto-t113x-linux$ ./build.sh pack
```
Currently, it is not possible to update the device tree alone. Therefore, after compiling the device tree file, you need to package the image, create an SD card image, and burn it to the development board to update the device tree file.



   [dill]: <https://github.com/joemccann/dillinger>
   [git-repo-url]: <https://github.com/joemccann/dillinger.git>
   [john gruber]: <http://daringfireball.net>
   [df1]: <http://daringfireball.net/projects/markdown/>
   [markdown-it]: <https://github.com/markdown-it/markdown-it>
   [Ace Editor]: <http://ace.ajax.org>
   [node.js]: <http://nodejs.org>
   [Twitter Bootstrap]: <http://twitter.github.com/bootstrap/>
   [jQuery]: <http://jquery.com>
   [@tjholowaychuk]: <http://twitter.com/tjholowaychuk>
   [express]: <http://expressjs.com>
   [AngularJS]: <http://angularjs.org>
   [Gulp]: <http://gulpjs.com>

   [PlDb]: <https://github.com/joemccann/dillinger/tree/master/plugins/dropbox/README.md>
   [PlGh]: <https://github.com/joemccann/dillinger/tree/master/plugins/github/README.md>
   [PlGd]: <https://github.com/joemccann/dillinger/tree/master/plugins/googledrive/README.md>
   [PlOd]: <https://github.com/joemccann/dillinger/tree/master/plugins/onedrive/README.md>
   [PlMe]: <https://github.com/joemccann/dillinger/tree/master/plugins/medium/README.md>
   [PlGa]: <https://github.com/RahulHP/dillinger/blob/master/plugins/googleanalytics/README.md>
