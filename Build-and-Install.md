## Webots Installation
Webots is a prerequisite to use the `webots_ros2` package.
It can be downloaded from the [Github repository](https://github.com/cyberbotics/webots/releases/latest) or build from [the sources](https://github.com/cyberbotics/webots).
The installation is straightforward, but if need the installation instructions can be found [here](https://www.cyberbotics.com/doc/guide/installing-webots).

Alternatively, you can also get let `webots_ros2` download Webots automatically by click `Automatic` in a window that appears when you lunch an example.

### Multiple Installations of Webots
If you have more than one installation of Webots, ROS2 will look for Webots at the following locations (in this order):
1. If the `ROS2_WEBOTS_HOME` environment variable is set, ROS2 will use the Webots in this folder.
3. If the `WEBOTS_HOME` environment variable is set, ROS2 will use the Webots in this folder.
4. If none of the previous point is set/installed ROS2 will look for Webots in the default installation paths (e.g. `/usr/local/webots`).
5. If Webots couldn't be found, `webots_ros2` will show a window and offer automatic Webots installation.

## Building `webots_ros2` Package
The following instructions assume that a [ROS2 workspace](https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html) is already available.

### Linux
```bash
source /opt/ros/$ROS_DISTRO/local_setup.bash

# Retrieve the sources
cd /path/to/ros2_ws
git clone --recurse-submodules -b $ROS_DISTRO https://github.com/cyberbotics/webots_ros2.git src/webots_ros2

# Check dependencies
rosdep update
rosdep install --from-paths src --ignore-src --rosdistro $ROS_DISTRO

# Building packages
colcon build

# Source this workspace (careful when also sourcing others)
source install/local_setup.bash
```

#### Windows
```bash
C:\opt\ros\foxy\x64\setup.bat

# Retrieve the sources
cd /path/to/ros2_ws
git clone --recurse-submodules -b $ROS_DISTRO https://github.com/cyberbotics/webots_ros2.git src/webots_ros2

# Building packages
colcon build

# Source this workspace (careful when also sourcing others)
call install\local_setup.bat
```

#### Dependencies

On Windows, you have to compile dependencies manually.

If you use Foxy you have to clone the following:
```
git clone --branch=foxy https://github.com/ros-controls/ros2_control.git src/ros2_control
git clone --branch=foxy https://github.com/ros-controls/ros2_controllers.git src/ros2_controllers
```

Then you can chose to clone the next packages:
```
git clone --branch=ros2 https://github.com/ros-perception/vision_msgs.git src/vision_msgs
git clone --branch=ros2 https://github.com/ros-drivers/ackermann_msgs.git src/ackermann_msgs
git clone --branch=release/foxy/control_msgs https://github.com/ros-gbp/control_msgs-release.git src/control_msgs
git clone --branch=release/foxy/angles https://github.com/ros2-gbp/angles-release.git src/angles
git clone --branch=foxy-devel https://github.com/ros-controls/realtime_tools.git src/realtime_tools
```

Otherwise, the `rosinstall_generator` tool can help us:
```
pip install rosinstall_generator
rosinstall_generator vision_msgs ackermann_msgs control_msgs angles realtime_tools --rosdistro ${ROS_DISTRO} > deps.repos
vcs import src < deps.repos
```

<details>
<summary>Webots build from sources ?</summary>

You will need to be able to launch Webots from terminal.

After sourcing the .bat file of your ROS distribution, you will have to add the following at the beginning of `PATH` as your distribution might link to another `Qt5Widgets.dll` and msys64 might link to another python version:
```
set PATH=C:\msys64\home\user\webots\msys64\mingw64\bin;C:\Python38\;C:\Python38\Scripts\;C:\msys64\mingw64\bin;C:\msys64\usr\bin;C:\Users\user\AppData\Roaming\Python\Python38\Scripts;%PATH%
```

</details>

### macOS
```bash
source ~/ros2/local_setup.zsh

# Retrieve the sources
cd /path/to/ros2_ws
git clone --recurse-submodules -b $ROS_DISTRO https://github.com/cyberbotics/webots_ros2.git src/webots_ros2

# Building packages
colcon build

# Source this workspace (careful when also sourcing others)
source install/local_setup.zsh
```

The packages can now be used as regular ROS packages.

Refer to the [colcon tutorial](https://index.ros.org//doc/ros2/Tutorials/Colcon-Tutorial) for more information on building ROS2 workspace with colcon.