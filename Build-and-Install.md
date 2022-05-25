## Webots Installation
Webots is a prerequisite to use the `webots_ros2` package.
It can be downloaded from the [Github repository](https://github.com/cyberbotics/webots/releases/latest) or built from [the sources](https://github.com/cyberbotics/webots/wiki).

Alternatively, you can also get let `webots_ros2` download Webots automatically by clicking `Automatic` in a window that appears when you launch an example.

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

#### Windows

Make sure to run the following commands from the `x64 Native Tools Command Prompt for VS 2019` as an Administrator:
```bash
# Install pip dependencies
pip install rosinstall_generator colcon-common-extensions lark vcstool

# Source ROS 2 environment
call C:\dev\ros2_foxy\local_setup.bat

# Retrieve the sources
cd \path\to\ros2_ws
git clone --recurse-submodules https://github.com/cyberbotics/webots_ros2.git src/webots_ros2

# Install ROS 2 dependencies
rosinstall_generator --deps-only --deps --from-path=src --exclude-path=C:\dev\ros2_foxy --exclude=moveit > deps.repos
vcs import src < deps.repos

# Building packages
colcon build

# Source this workspace (careful when also sourcing others)
call install\local_setup.bat
```

> Note: The MoveIt2 and Navigation2 dependencies will not be installed with the procedure above. Therefore, to run `webots_ros2` examples with MoveIt2 and Navigation2 dependencies you have to make sure to manage these dependencies.

<details>
<summary>Webots build from sources?</summary>

You will need to be able to launch Webots from terminal.

After sourcing the .bat file of your ROS distribution, you will have to add the following at the beginning of `PATH` as your distribution might link to another `Qt5Widgets.dll` and msys64 might link to another python version:
```
set PATH=C:\msys64\home\user\webots\msys64\mingw64\bin;C:\Python38\;C:\Python38\Scripts\;C:\msys64\mingw64\bin;C:\msys64\usr\bin;C:\Users\user\AppData\Roaming\Python\Python38\Scripts;%PATH%
```

</details>

### macOS
```bash
# Install pip dependencies
pip3 install rosinstall_generator colcon-common-extensions lark vcstool

# Source ROS 2 environment
source ~/ros2_foxy/ros2-osx/local_setup.zsh

# Retrieve the sources
cd /path/to/ros2_ws
git clone --recurse-submodules https://github.com/cyberbotics/webots_ros2.git src/webots_ros2

# Install ROS 2 dependencies
rosinstall_generator --deps-only --deps --from-path=src --exclude-path=$HOME/ros2_foxy/ros2-osx --exclude=moveit > deps.repos
vcs import src < deps.repos

# Building packages
colcon build

# Source this workspace (careful when also sourcing others)
source install/local_setup.zsh
```

The packages can now be used as regular ROS packages.

Refer to the [colcon tutorial](https://index.ros.org//doc/ros2/Tutorials/Colcon-Tutorial) for more information on building ROS2 workspace with colcon.