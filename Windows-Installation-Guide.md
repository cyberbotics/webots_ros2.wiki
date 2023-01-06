## Install `webots_ros2`

On Windows, WSL (Windows Subsystem for Linux) allows to improve the user experience with ROS2 compared to native Windows installation, as it runs on a Linux platform.
You can then either install `webots_ros2` from the official released package, or install it from the last up-to-date sources committed on this repository.

### Install WSL2
Install WSL with an Ubuntu version which is compatible with your ROS distribution and upgrade to WSL2 following the [official Microsoft tutorial](https://learn.microsoft.com/en-us/windows/wsl/install).

### Install ROS2
Install ROS2 inside Ubuntu WSL, following the [official ROS tutorial](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html).

### Install `webots_ros2` distributed package
The following command must be run inside the WSL environment.
```bash
sudo apt-get install ros-$ROS_DISTRO-webots-ros2
```

### Install `webots_ros2` from sources
The following commands must be run inside the WSL environment.
```bash
# Create a ROS2 workspace
mkdir -p ~/ros2_ws/src

# Source ROS2 environment
source /opt/ros/$ROS_DISTRO/setup.bash

# Retrieve the sources
cd ~/ros2_ws
git clone --recurse-submodules https://github.com/cyberbotics/webots_ros2.git src/webots_ros2

# Install dependencies
sudo apt install python3-pip python3-rosdep python3-colcon-common-extensions
sudo rosdep init && sudo apt-get update && rosdep update
rosdep install --from-paths src --ignore-src --rosdistro $ROS_DISTRO

# Building packages
colcon build

# Source this workspace (careful when also sourcing others)
source install/local_setup.bash
```

## Launch demos
WSL doesn't support hardware acceleration. Therefore, Webots should be started on Windows, while the ROS part is running inside WSL.
 
To do so, the following commands must be run inside the WSL environment.
```bash
source /opt/ros/$ROS_DISTRO/setup.bash

# To start a specific Windows Webots installation, set WEBOTS_HOME by using the mount point "/mnt" (e.g. C:\Program Files\Webots)
export WEBOTS_HOME=/mnt/c/Program\ Files/Webots

# If installed from sources, source the ROS2 workspace
source install/local_setup.bash

# Start package (e.g. webots_ros2_epuck)
ros2 launch webots_ros2_epuck robot_launch.py 
```

Running `webots_ros2` inside WSL is very similar to Linux. The only difference is in how the Webots installation folder is specified.

The packages can now be used as regular ROS packages.

Refer to the [colcon tutorial](https://index.ros.org//doc/ros2/Tutorials/Colcon-Tutorial) for more information on building ROS2 workspace with colcon.

## RViz troubleshooting
With recent versions of WSL2, RViz should work out of the box.

You can check if it works correctly by running any example that uses RViz, for example:
```bash
ros2 launch webots_ros2_tiago robot_launch.py rviz:=true slam:=true
```
The Tiago robot can be controlled using:
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

With older WSL versions, RViz2 may not work directly, as no display is available. To use RViz, you can either upgrade WSL or enable X11 forwarding.

### Upgrade WSL
In a Windows shell:
```bash
wsl --update
```

### Enable X11 forwarding
For older versions of WSL, the following steps can be followed:
1. Install [VcXsrv](https://sourceforge.net/projects/vcxsrv/).
2. Launch VcXsrv. You can leave most of the parameters default, except the `Extra settings` page, where you must set `Clipboard`, `Primary Selection` and `Disable access control` and unset `Native opengl`.
3. You can save the configuration for future launches.
4. Click on `Finish`, you will see that the X11 server is running in the icon tray. 
5. In your WSL environment, export the `DISPLAY` variable.
    ```bash
    export DISPLAY=$(ip route list default | awk '{print }'):0
    ```
    You can add this to your `.bashrc`, so that it is set for every future WSL environment.
    ```bash
    echo "export DISPLAY=$(ip route list default | awk '{print }'):0" >> ~/.bashrc
    ```