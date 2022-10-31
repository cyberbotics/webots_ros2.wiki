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

On macOS, a solution based on Docker containers allows to improve the user experience with ROS2 compared to native macOS installation, as it allows to run ROS on a Linux platform. The Docker container is responsible to run all the ROS part and connects to the host machine through TCP connection to start Webots. A shared folder allows to transfer the world and other resource files.

#### Build the Dockerfile
Install the Docker Desktop application on your machine following the [official Docker tutorial](https://docs.docker.com/desktop/install/mac-install/).

Copy the following lines in a text file and save it with the name `Dockerfile` in an empty folder. The file is made for the Humble distribution. It is also possible to install another distribution instead by modifying a few lines of the Dockerfile.
```bash
FROM arm64v8/ros:humble-perception
SHELL ["/bin/bash", "-c"]

ARG HOST_SHARED_DIRECTORY
ARG CONTAINER_SHARED_DIRECTORY

# Environment variable for shared folder information
ENV WEBOTS_SHARED_FOLDER=$HOST_SHARED_DIRECTORY:$CONTAINER_SHARED_DIRECTORY

# Create shared directory and ros2 workspace
RUN mkdir -p $CONTAINER_SHARED_DIRECTORY
RUN mkdir -p ~/ros2_ws/src

# Install ROS2 Humble desktop
RUN sudo apt update && sudo apt install curl gnupg lsb-release -y
RUN sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
RUN sudo apt update
RUN sudo apt upgrade -y
RUN sudo apt install ros-humble-desktop -y

# Clone webots_ros2 sources and configure for arm64 architecture
RUN source /opt/ros/humble/setup.bash
RUN git clone --recurse-submodules https://github.com/cyberbotics/webots_ros2.git ~/ros2_ws/src/webots_ros2
RUN cd ~/ros2_ws/src/webots_ros2/webots_ros2_driver/webots && git checkout arm64 && cd ~/ros2_ws

# Install ros dependencies
RUN sudo apt install python3-pip python3-rosdep python3-colcon-common-extensions -y
RUN sudo rosdep update
RUN rosdep install --from-paths ~/ros2_ws/src --ignore-src --rosdistro humble -y

# Build packages
RUN source /opt/ros/humble/setup.bash && cd ~/ros2_ws && colcon build
```

Start the Docker Desktop application and open a terminal to build the Dockerfile into an image. The build arguments must be used to give a path to a folder of your host machine that is going to be the shared folder, e.g. `/Users/username/shared` and also a path to a folder in the container, e.g. `/shared`. Give it an optional arbitrary tag, e.g. `cyberbotics/webots_ros2_docker:latest`.
```bash
cd path/to/the/Dockerfile
docker build . --file Dockerfile --tag cyberbotics/webots_ros2_docker:latest --build-arg HOST_SHARED_DIRECTORY=/Users/username/shared --build-arg CONTAINER_SHARED_DIRECTORY=/shared
```

#### Run the Docker container
On Docker Desktop, in the `Images` tab, RUN the image you have just built `cyberbotics/webots_ros2_docker:latest`.

In the pop-up window, open the pull-down `Optional Settings` menu. You can optionally choose a name for your container.

In the `Volumes` section, give the same paths for the host and container folders to be shared as given in the Dockerfile.

Click on the `Run` button to start the container.

The container is fully configured. It can be shut down from the Docker Desktop application and restarted at any time, with exactly the same configuration. There is no need to repeat these steps every time you need to use the package.
 
## Launch demos
 
### Linux
```bash
source /opt/ros/$ROS_DISTRO/setup.bash

# To start a specific Webots installation, set WEBOTS_HOME
export WEBOTS_HOME=/usr/local/webots

# If installed from sources, source the ROS2 workspace
source install/local_setup.bash

# Start demo package (e.g. webots_ros2_epuck)
ros2 launch webots_ros2_epuck robot_launch.py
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
 
The server can be downloaded here: [local_simulation_server.py](https://github.com/cyberbotics/webots-server/blob/enhancement-add-local-webots-server/local_simulation_server.py). Specify the installation folder (e.g. `/Applications/Webots.app`) and run the server using the following commands in a host terminal (not in the container):
```bash
export WEBOTS_HOME=/Applications/Webots.app
python3 local_simulation_server.py
```

Run the container from the `Container` tab of the Docker Desktop application and copy its id. In a new terminal, the container can be executed with its id.
```bash
docker exec -it <id> bash
```

In the same terminal (in the container), execute the following commands to start a package
```bash
# Source ROS2
source /opt/ros/humble/setup.bash

# Source the ROS2 workspace
cd ~/ros2_ws
source install/local_setup.bash

# Start package (e.g. webots_ros2_epuck)
ros2 launch webots_ros2_epuck robot_launch.py 
```

The packages can now be used as regular ROS packages.

Refer to the [colcon tutorial](https://index.ros.org//doc/ros2/Tutorials/Colcon-Tutorial) for more information on building ROS2 workspace with colcon.