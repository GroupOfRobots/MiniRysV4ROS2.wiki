# Robot (BeagleBone Green Wireless) software setup
The following instructions describe how to prepare a BeagleBone Green Wireless for both hardware and software of MiniRyś robot

---
#### Table of contents
<!-- MarkdownTOC -->

- [Prepare the base of operations](#prepare-the-base-of-operations)
- [Prepare the BBGW](#prepare-the-bbgw)
- [Install ROS2](#install-ros2)
    - [From pre-compiled package](#from-pre-compiled-package)
    - [Build from source](#build-from-source)
- [Build and install RysROS2](#build-and-install-rysros2)

<!-- /MarkdownTOC -->

## Prepare the base of operations
Note: the BeagleBone should NOT be plugged into our custom cape yet.

1. Download Debian Stretch IoT image from http://beagleboard.org/latest-images
2. Unpack with `unxc -dkv <image_file.img.xz>`
4. To SD card it goes:
    ```sh
    [sudo] dd if=<image_file.img> of=/dev/<device> bs=4M
    [sudo] sync
    ```
    Note: `<device>` will most likely be something like `mmcblk0`
    Note2: `sync` forces to flush all caches to their respective devices
5. Boot the BBGW and connect to it:
    * Put the card into BBGW
    * Plug the BBGW into your PC with a microUSB cable (it should boot automatically)
    * After a minute or so 2 new network interfaces should appear on your computer (`usb0` and `usb1`), connect using one of them and check the IP of the gate (typically something like `192.168.6.2`)
    * SSH into the BBGW: `ssh debian@192.168.6.2`, default password should be `temppwd`

## Prepare the BBGW
1. Setup accounts, passwords, groups, permissions...
    * `passwd` and change password to `debian`
    * `sudo su` to change to root user, confirm with newly set password
    * `passwd` and set up root user's password as `root`
    * `nano /etc/ssh/sshd_config`, uncomment line 32 `#PermitRootLogin` (remove the `#`) and replace the argument with `yes` to enable root login via SSH
    * `groupadd -f rpmgs; groupadd -f gpio; groupadd -f i2c; groupadd -f spi` to create groups for hardware
    * `usermod -aG rpmsg,gpio,i2c,spi debian` to add user debian to those groups
    * TODO: enable shutting down as debian
    * TODO: disable ssh connections before shutdown
    * TODO: `limits.conf`
    * `exit`, `logout` or CTRL-D to logout from root back to debian
2. Setup network
    * (Based on [this tutorial](https://www.digikey.com/en/maker/blogs/how-to-setup-wifi-on-the-beaglebone-black-wireless/f6452fa17bd24347a59f306355ebfef8))
    * open connection manager `sudo connmanctl`
    * `enable wifi`
    * `scan wifi`
    * `services` will list available networks, find desired network on the list and note it's ID (something like `wifi_506583d4fc5e_4449524543542d726f6b752d383736_managed_psk`)
    * `agent on`
    * `connect <NetworkID>` (it will ask for the password)
    * `quit` will close connection manager
    * now BBGW should connect to that network automatically on every boot so it can be run independently e.g. from an USB charger
3. Remove unneeded software slowing BBGW down
    * TODO: verify the list, add actual commands
    * apache
    * pulseaudio
    * cloud9
    * nodejs
    * whatnot
4. Install newest kernel from `4.4.x-ti-rt` branch
    * check the newest version: `apt search linux-image 4.4. ti-rt`
    * install the newest version: `sudo apt install linux-{,firmware-}image-4.4.<version>`
    * modify the uboot config to disable overlays, enable device tree etc
        * open config with `sudo nano /boot/uEnv.txt`
        * edit appropriate lines to read:
            * `dtb=am335x-bonegreen-wireless.dtb`
            * `enable_uboot_overlays=0`
            * `disable_uboot_overlay_video=1`
            * `disable_uboot_overlay_audio=1`
            * `enable_uboot_cape_universal=0`
            * `cmdline=coherent_pool=1M net.ifnames=0 quiet cape_universal=disable`
            * TODO: verify
    * reboot: `systemctl reboot -i`
5. Configure hardware: DTB, init scripts, PRU firmware...
    * clone configuration repo: `git clone https://github.com/GroupOfRobots/RobotConfig.git rys-config`
    * clone PRU firmware repo: `git clone https://github.com/GroupOfRobots/RobotPRU.git rys-pru`
    * setup DTB:
        * `cd /opt/source/dtb-4.4-ti`
        * `git pull`
        * `cp ~/rys-config/DevTree/am335x-bonegreen-wireless-irys.dts src/arm/`
        * `cp ~/rys-config/DevTree/am335x-bonegreen-irys.dtsi src/arm/`
        * `make`
        * `sudo make install` (or ```sudo cp src/arm/am335x-bonegreen-wireless-irys.dtb /boot/dtbs/`uname -r`/```)
        * `sudo nano /etc/uEnv.txt` to open uboot config
        * change dtb line to `dtb=am335x-bonegreen-wireless-irys.dtb` (add `-irys` suffix), save and exit
        * `cd` (to return to homedir)
    * setup PRU firmware
        * `sudo mv /lib/firmware/am335x-pru0-fw /lib/firmware/am335x-pru0-fw-backup`
        * `sudo mv /lib/firmware/am335x-pru1-fw /lib/firmware/am335x-pru1-fw-backup`
        * `sudo cp ~/rys-pru/Binaries/pru1_stepstick_controller.out /lib/firmware`
        * `sudo ln -s /lib/firmware/pru1_stepstick_controller.out /lib/firmware/am335x-pru1-fw`
    * setup init script
        * `sudo cp ~/rys-config/scripts/rys_init.sh /usr/sbin/`
        * `sudo chmod +x /usr/sbin/rys_init.sh`
        * `sudo cp ~/rys-config/scripts/rys_startup.service /etc/systemd/system/`
        * `sudo systemctl enable rys_startup.service`
    * reboot: `systemctl reboot -i`

From this point BBGW is ready to work with our custom cape.

## Install ROS2
### From pre-compiled package
_TODO_
Not available yet. No official packages for armhf (only aarch64), perhaps we'll provide custom-built package.

### Build from source
Follow [our instructions](ROS2-compilation-robot).

## Build and install RysROS2
* clone repo: (in homedir) `git clone https://github.com/GroupOfRobots/RysROS2.git rys-ros2`
* enter the directory `cd ~/rys-ros2`
* install ROS2: `source ~/ros2/install/setup.bash` (modify the extension if using different shell)
* compile: `ament build` or `./compile.sh`
* install: `source ~/rys-ros2/install/setup.bash`

From now on, sourcing the 'final' workspace will source the 'parent' ones automatically.
