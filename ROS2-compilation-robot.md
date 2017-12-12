# Building ROS2 for the MiniRyś robot
Based on [official installation instructions](https://github.com/ros2/ros2/wiki/Linux-Development-Setup).

This covers preparing a fresh system (either [virtual in QEMU](Virtual-machine-setup) or on a [BeagleBone Wireless Green](Robot-software-setup)) for building a subset of ROS2 that is needed for running the robot side of MiniRyś software stack.

ROS2 for remote management side will be described separately.

---
#### Table of contents
<!-- MarkdownTOC -->

- [Prepare system](#prepare-system)
- [Get ROS2 sources](#get-ros2-sources)
	- [\(Optional\) Disable Python packages](#optional-disable-python-packages)
- [Build ROS2](#build-ros2)
- [\(optional\) Pack and compress ROS2 for moving across devices](#optional-pack-and-compress-ros2-for-moving-across-devices)

<!-- /MarkdownTOC -->

## Prepare system
Differences compared to official instruction:
* first install `dirmngr`, needed for `apt-key adv`
* removed `libopencv-dev` from list of packages - cuts the list of packages and installed size by about 75%
* no testing/rviz/etc dependencies as we won't use them
* additional dependencies that were not listed explicitly (possibly implicite dependencies of OpenCV/testing libraries)

```sh
sudo apt install dirmngr
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -cs` main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver ha.pool.sks-keyservers.net --recv-keys 421C365BD9FF1F717815A3895523BAEEB01FA116
sudo apt update
sudo apt install git wget cppcheck cmake python-empy python3-dev python3-empy python3-nose python3-pip python3-pyparsing python3-setuptools python3-vcstool python3-yaml libtinyxml-dev libeigen3-dev
sudo apt install libasio-dev libtinyxml2-dev
sudo apt install libpocofoundation46 libpcre++-dev zlib1g-dev
```

## Get ROS2 sources
Differences: disable some packages we won't use and we don't want to compile

```sh
mkdir -p ~/ros2/src
cd ~/ros2
wget https://raw.githubusercontent.com/ros2/ros2/release-latest/ros2.repos
vcs-import src < ros2.repos
touch src/ros2/rviz/AMENT_IGNORE
touch src/ros2/demos/AMENT_IGNORE
touch src/ros2/ros1_bridge/AMENT_IGNORE
```

### (Optional) Disable Python packages
Note: not tested!

Note2: with this it's possible some of the dependencies installed in step 1 are not required anymore (but not all - e.g. `vcstool` is required anyway)

_TODO: Test and verify_

We ~can~ _should be able to_ safely disable everything python-related in ROS2, as we're only using C++ on robot's side.
Follow [cross-compilation guide](https://github.com/ros2/ros2/tree/master/arm_crosscompilation) for that part.

## Build ROS2
Differences:
* disable building/running tests
* add CPU flags for BeagleBone target
* don't symlink - it makes the built code uncopyable

Note: if ROS2 compiled using this method 'misbehaves', try compiling it without `--cmake-args` param and using that version.

```sh
src/ament/ament_tools/scripts/ament.py build --cmake-args -DCMAKE_CXX_FLAGS='-mcpu=cortex-a8 -mfloat-abi=hard -mfpu=neon -mtune=cortex-a8'
```

## (optional) Pack and compress ROS2 for moving across devices
(archive name can, and sometimes should, be different)
```sh
tar zcvf ros2_release1_cortexa8.tar.gz ~/ros2
```
