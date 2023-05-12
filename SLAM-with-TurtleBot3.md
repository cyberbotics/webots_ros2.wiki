![TurtleBot3 Burger SLAM](assets/turtlebot3_slam.png)

> Before proceeding, make sure you have the `webots_ros2` package installed — [Getting Started](Getting-Started).

In this tutorial, we want to show you how to use SLAM with Webots simulated TurtleBot3 Burger.
You will see that Webots uses a standard ROS2 interface that can be used with the TurtleBot3 SLAM package without modifications.

## Install `turtlebot3_cartographer` Package for ROS2

```bash
sudo apt install ros-${ROS_DISTRO}-turtlebot3-cartographer
```

<details>
<summary>or compile the package from source</summary>

To compile the `turtlebot3_navigation2` package do the following:
```bash
source /opt/ros/${ROS_DISTRO}/local_setup.bash

# Retrieve the sources
cd /path/to/ros2_ws
git clone -b ${ROS_DISTRO}-devel https://github.com/ROBOTIS-GIT/turtlebot3.git src/turtlebot3

# Check dependencies
rosdep update
rosdep install --from-paths src --ignore-src --rosdistro ${ROS_DISTRO}

# Building packages
colcon build --packages-up-to turtlebot3_navigation2
source install/local_setup.bash
```
</details>

## Run Cartographer

### SLAM

Once the `turtlebot3_cartographer` package is installed, you can launch the Webots simulation with SLAM tools:
```bash
ros2 launch webots_ros2_turtlebot robot_launch.py slam:=true
```

You can move the robot around with:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

![TurtleBot3 Burger SLAM](assets/turtlebot3_slam.gif)

> On the [official TurtleBot3 website](https://emanual.robotis.com/docs/en/platform/turtlebot3/overview/#turtlebot3) you can find more information about [SLAM](https://emanual.robotis.com/docs/en/platform/turtlebot3/ros2_slam/) configuration.

### Navigation

Once the `turtlebot3_cartographer` package is installed, you can launch the Webots simulation with Navigation tools:
```bash
ros2 launch webots_ros2_turtlebot robot_launch.py nav:=true
```