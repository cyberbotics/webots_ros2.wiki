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
source /opt/ros/$ROS_DISTRO/setup.bash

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
source /opt/ros/$ROS_DISTRO/setup.bash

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

On macOS, a solution based on Docker containers allows to improve the user experience with ROS2 compared to native macOS installation, as it allows to run ROS on a Linux platform. The Docker container is responsible to run all the ROS part and connects to the host machine through TCP connection to start Webots. A shared folder allows to transfer the world and starting parameters.

#### Download ROS2 Docker image
Install the Docker Desktop application on your machine following the [official Docker tutorial](https://docs.docker.com/desktop/install/mac-install/).

Start the application and open a terminal to pull the arm64 humble image:
```bash
docker pull arm64v8/humble-perception
```

#### Configure the container
On Docker Desktop, in the `Images` tab, RUN the image you just pulled `arm64v8/humble-perception`.

In the pop-up window, open the pull-down `Optional Settings` menu. You can optionally choose a name for your container.

In the `Volumes` section, give a path to a folder of your host machine that is going to be the shared folder, e.g. `/Users/username/shared`. Give also a path to a folder in the container, e.g. `/shared`.

In the `Environment Vars` section, add a new key `WEBOTS_SHARED_FOLDERS` with the value in the following format: `host_folder:container_folder`, e.g. `/Users/username/shared:/shared`.

Click on the `Run` button to start the container.

#### Install `webots_ros2` from sources
On Docker Desktop, in the `Containers` tab, copy the container id. In a terminal, open the container with its id.
```bash
docker exec -it <id> bash
```

Install ROS2 inside the container, following the [official ROS tutorial](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html).

The following commands must be run inside the container to install `webots_ros2`.
```bash
# Create a ROS2 workspace
mkdir -p ~/ros2_ws/src

# Source ROS2 environment
source /opt/ros/humble/setup.bash

# Retrieve the sources
cd ~/ros2_ws
git clone --recurse-submodules --branch develop https://github.com/cyberbotics/webots_ros2.git src/webots_ros2

# Change the libController submodule branch
cd src/webots_ros2/webots_ros2_driver/webots
git checkout arm64
cd ~/ros2_ws

# Install dependencies
sudo apt install python3-pip python3-rosdep python3-colcon-common-extensions
sudo rosdep init && rosdep update
rosdep install --from-paths src --ignore-src --rosdistro humble

# Building packages
colcon build

# Source this workspace (careful when also sourcing others)
source install/local_setup.bash
```

The container is completely configured. It can be shutdown from the Docker Desktop application and restarted at any time, with the exact same configuration. There is no need to repeat these steps everytime you need to use the package.
 
## Launch demos
 
### Linux
```bash
source /opt/ros/$ROS_DISTRO/setup.bash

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
source /opt/ros/$ROS_DISTRO/setup.bash

# To start a specific Windows Webots installation, set WEBOTS_HOME by using the mount point "/mnt" (e.g. C:\Program Files\Webots)
export WEBOTS_HOME=/mnt/c/Program\ Files/Webots

# If installed from sources, source the ROS2 workspace
source install/local_setup.bash

# Start package (e.g. webots_ros2_epuck)
ros2 launch webots_ros2_epuck robot_launch.py 
```

Running `webots_ros2` inside WSL is very similar to Linux. The only difference is in how the Webots installation folder is specified.

### macOS
As mentioned in the installation section, the package uses the shared folder to communicate with Webots from the container to the host. For the package to start Webots on the host, a local simulation server must be started.
 
The server can be found here: [local_simulation_server.py](https://github.com/cyberbotics/webots-server/blob/main/local_simulation_server.py). Run the server on port 2000 using the following command in the terminal on the host:
```bash
python3 local_simulation_server.py 2000
```

The following commands must be started from another terminal running the Docker container.
```bash
source /opt/ros/humble/setup.bash

# Source the ROS2 workspace
source install/local_setup.bash

# Start package (e.g. webots_ros2_epuck)
ros2 launch webots_ros2_epuck robot_launch.py 
```

Running `webots_ros2` inside WSL is very similar to Linux. The only difference is in how the Webots installation folder is specified.

The packages can now be used as regular ROS packages.

Refer to the [colcon tutorial](https://index.ros.org//doc/ros2/Tutorials/Colcon-Tutorial) for more information on building ROS2 workspace with colcon.