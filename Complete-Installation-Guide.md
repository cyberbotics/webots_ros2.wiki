This guide gives you the complete set of instructions on how to install `webots_ros2` (official distributed package and from sources) and on how to launch the demos on Linux, Windows and macOS.

## Webots Installation
Webots is a prerequisite to use the `webots_ros2` package.
It can be downloaded from the [Github repository](https://github.com/cyberbotics/webots/releases/latest) or built from [the sources](https://github.com/cyberbotics/webots/wiki).

Alternatively, you can also let `webots_ros2` download Webots automatically. This option appears when you launch a demo of the package and no Webots installation is found.

### Multiple Installations of Webots
If you have more than one installation of Webots, ROS2 will look for Webots at the following locations (in this order):
1. If the `ROS2_WEBOTS_HOME` environment variable is set, ROS2 will use the Webots in this folder, regardless of its version.
2. If the `WEBOTS_HOME` environment variable is set, ROS2 will use the Webots in this folder, regardless of its version.
3. If none of the previous points is set/installed ROS2 will look for Webots in the default installation paths for a compatible version:
    * **Linux**: `/usr/local/webots` and `/snap/webots/current/usr/share/webots`.
    * **Windows Subsystem for Linux (WSL) and Windows**: `C:\Program Files\Webots`.
    * **macOS**: `/Applications/Webots.app`. 
4. If Webots couldn't be found, `webots_ros2` will show a window and offer automatic Webots installation of the last compatible version.

## Install `webots_ros2`

### Linux

#### Install `webots_ros2` distributed package
```bash
sudo apt-get install ros-$ROS_DISTRO-webots-ros2
```

#### Install `webots_ros2` from sources
```bash
# Create a ROS2 workspace
mkdir -p ~/ros2_ws/src

# Source ROS2 environment
source /opt/ros/$ROS_DISTRO/local_setup.bash

# Retrieve the sources
cd ~/ros2_ws
git clone --recurse-submodules https://github.com/cyberbotics/webots_ros2.git src/webots_ros2

# Install dependencies
sudo apt install python3-pip python3-rosdep python3-colcon-common-extensions
sudo rosdep init && rosdep update
rosdep install --from-paths src --ignore-src --rosdistro $ROS_DISTRO

# Building packages
colcon build

# Source this workspace (careful when also sourcing others)
source install/local_setup.bash
```

### Windows

On Windows, WSL (Windows Subsystem for Linux) allows to improve the user experience with ROS2 compared to native Windows installation, as it runs on a Linux platform.

#### Install WSL2
Install WSL with an Ubuntu version which is compatible with your ROS distribution and upgrade to WSL2 following the [official Microsoft tutorial](https://learn.microsoft.com/en-us/windows/wsl/install).

#### Install ROS2
Install ROS2 inside Ubuntu WSL, following the [official ROS tutorial](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html).

#### Install `webots_ros2` distributed package
The following command must be run inside the WSL environment.
```bash
sudo apt-get install ros-$ROS_DISTRO-webots-ros2
```

#### Install `webots_ros2` from sources
The following commands must be run inside the WSL environment.
```bash
# Create a ROS2 workspace
mkdir -p ~/ros2_ws/src

# Source ROS2 environment
source /opt/ros/$ROS_DISTRO/local_setup.bash

# Retrieve the sources
cd ~/ros2_ws
git clone --recurse-submodules https://github.com/cyberbotics/webots_ros2.git src/webots_ros2

# Install dependencies
sudo apt install python3-pip python3-rosdep python3-colcon-common-extensions
sudo rosdep init && rosdep update
rosdep install --from-paths src --ignore-src --rosdistro $ROS_DISTRO

# Building packages
colcon build

# Source this workspace (careful when also sourcing others)
source install/local_setup.bash
```

### macOS

#### Install `webots_ros2` from sources
```bash
# Create a ROS2 workspace
mkdir -p ~/ros2_ws/src

# Install pip dependencies
pip3 install rosinstall_generator colcon-common-extensions lark vcstool

# Source ROS 2 environment
source ~/ros2_foxy/ros2-osx/local_setup.zsh

# Retrieve the sources
cd ~/ros2_ws
git clone --recurse-submodules https://github.com/cyberbotics/webots_ros2.git src/webots_ros2

# Install ROS 2 dependencies
rosinstall_generator --deps-only --deps --from-path=src --exclude-path=$HOME/ros2_foxy/ros2-osx --exclude=moveit > deps.repos
vcs import src < deps.repos

# Building packages
colcon build

# Source this workspace (careful when also sourcing others)
source install/local_setup.zsh
```

## Launch demos
 
### Linux
```bash
source /opt/ros/$ROS_DISTRO/local_setup.bash

# To start a specific Webots installation, set WEBOTS_HOME
export WEBOTS_HOME=/usr/local/webots

# If installed from sources, source the ROS2 workspace
source install/local_setup.bash

# Start demo package (e.g. webots_ros2_epuck)
ros2 launch webots_ros2_universal_robot multirobot_launch.py
```

### Windows
WSL doesn't support hardware acceleration. Therefore, Webots should be started on Windows, while the ROS part is running inside WSL.
 
To do so, the following commands must be run inside the WSL environment.
```bash
source /opt/ros/$ROS_DISTRO/local_setup.bash

# To start a specific Windows Webots installation, set WEBOTS_HOME by using the mount point "/mnt" (e.g. C:\Program Files\Webots)
export WEBOTS_HOME=/mnt/c/Program\ Files/Webots

# If installed from sources, source the ROS2 workspace
source install/local_setup.bash

# Start package (e.g. webots_ros2_epuck)
ros2 launch webots_ros2_epuck robot_launch.py 
```

Running `webots_ros2` inside WSL is very similar to Linux. The only difference is in how the Webots installation folder is specified.

### macOS
```bash
source /opt/ros/$ROS_DISTRO/local_setup.bash

# To start a specific Webots installation, set WEBOTS_HOME
export WEBOTS_HOME=/Applications/Webots.app

# If installed from sources, source the ROS2 workspace
source install/local_setup.zsh

# Start demo package (e.g. webots_ros2_epuck)
ros2 launch webots_ros2_universal_robot multirobot_launch.py
```

The packages can now be used as regular ROS packages.

Refer to the [colcon tutorial](https://index.ros.org//doc/ros2/Tutorials/Colcon-Tutorial) for more information on building ROS2 workspace with colcon.