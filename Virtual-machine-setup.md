# Virtual device (QEMU)
This can be used for pseudo-cross-compilation - it should be faster than real hardware and easier to setup than regular cross-compilation (until ament gets better support for this).

Note: qemu has support for BeagleBoard target but no BeagleBone! So we have to use the generic virt target...

## Install qemu
`pacman -S qemu-headless qemu-headless-arch-extra`

## Create/install qemu system
Based on [this tutorial](https://translatedcode.wordpress.com/2016/11/03/installing-debian-on-qemus-32-bit-arm-virt-board/) and [this for mounting the image](http://alexeytorkhov.blogspot.com/2009/09/mounting-raw-and-qcow2-vm-disk-images.html)

1. Download kernel and initrd
    From Poland (FTP):
    ```sh
    wget -O installer-vmlinuz http://ftp.pl.debian.org/debian/dists/stable/main/installer-armhf/current/images/netboot/vmlinuz
    wget -O installer-initrd.gz http://ftp.pl.debian.org/debian/dists/stable/main/installer-armhf/current/images/netboot/initrd.gz
    ```
    From US (HTTP):
    ```sh
    wget -O installer-vmlinuz http://http.us.debian.org/debian/dists/stable/main/installer-armhf/current/images/netboot/vmlinuz
    wget -O installer-initrd.gz http://http.us.debian.org/debian/dists/stable/main/installer-armhf/current/images/netboot/initrd.gz
    ```
2. Set up system image
    ```sh
    qemu-img create -f qcow2 arm_system.qcow2 4G
    ```
3. Install the system
    ```sh
    qemu-system-arm -M virt -m 1024 -smp 2 -kernel installer-vmlinuz -initrd installer-initrd.gz -drive if=none,file=arm_system.qcow2,format=qcow2,id=sd -device virtio-blk-device,drive=sd -netdev user,id=mynet -device virtio-net-device,netdev=mynet -nographic -no-reboot
    ```
    * Note: this results in 1GB of RAM and 2 CPU cores available on the virtual device. Both can be increased if needed (shouldn't be).
    * This will boot the virtual device and display Debian installer.
    * Recommended settings:
        * Poland as timezone/region/mirror location
        * American English as language/keyboard layout/etc
        * Use whole virtual 'disk' (`/dev/vda`) as 1 partition (ext2, bootable, mount on `/`; use manual mode; no swap)
    * Note2: This will take some time.
    * Note3: After failing to install bootloader (GRUB) it will go back to main menu - select `Continue without boot loader`
4. Extract kernel image
    * `sudo modprobe nbd max_part=63`
    * `sudo qemu-nbd -c /dev/nbd0 arm_system.qcow2`
    * `sudo mount /dev/nbd0p1 /mnt/img` (create `/mnt/img` before)
    * `cp /mnt/img/boot/{vmlinuz,initrd.img}-* ./`
    * `sudo qemu-nbd -d /dev/nbd0`
    * (optional) `sudo modprobe -r nbd`
5. Run using the extracted kernel image
    Note: adjust kernel and initrd filenames
    ```sh
    qemu-system-arm -M virt -m 1024 -smp 2 -kernel vmlinuz-4.9.0-4-armmp-lpae -initrd initrd.img-4.9.0-4-armmp-lpae -append 'root=/dev/vda1' -drive if=none,file=arm_system.qcow2,format=qcow2,id=sd -device virtio-blk-device,drive=sd -netdev user,id=mynet -device virtio-net-device,netdev=mynet -nographic
    ```

## Build ROS2
Follow [our instructions](https://github.com/GroupOfRobots/RysROS2/wiki/ROS2-compilation-for-the-MiniRy%C5%9B-robot).