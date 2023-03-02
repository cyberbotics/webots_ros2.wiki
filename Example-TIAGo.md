_TIAGo robot combines perception, navigation, manipulation & Human-Robot Interaction skills out of the box!_  
&emsp; - [PAL Robotics](https://pal-robotics.com/robots/tiago/)

![](assets/tiago.png)

The TIAGo package contains two examples.
One example does SLAM and the other provides a navigation tool.
Those examples are slightly different with the ones of the [TurtleBot3 Burger](Example-TurtleBot3-Burger) as TIAGo runs the SLAM and the navigation directly from its launcher file.

### Prerequisite

To run this example, you need the `Navigation 2` package.
You can install it with
```bash
sudo apt install ros-$(ROS_DISTRO)-nav2-bringup
```

For the SLAM part, you will need `Slam Toolbox` for version 2023.0.2 and earlier:
```bash
sudo apt install ros-$(ROS_DISTRO)-slam-toolbox
```

For the SLAM part, you will need `Cartographer` for versions 2023.0.3 and later:
```bash
sudo apt install ros-$(ROS_DISTRO)-cartographer-ros
```
### TIAGo SLAM

Run the launch file of the TIAGo with the following options:
```
ros2 launch webots_ros2_tiago robot_launch.py rviz:=true slam:=true
```

In the second terminal launch [teleop_twist_keyboard](https://index.ros.org/p/teleop_twist_keyboard/github-ros2-teleop_twist_keyboard/) with:
```
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

You are now able to move the robot in the scene while the map is drawn RViz.

<img src="assets/tiago_slam.gif" alt="TIAGo Slam" width="800">

### TIAGo Navigation

Run the launch file of the TIAGo with the following options:
```
ros2 launch webots_ros2_tiago robot_launch.py rviz:=true nav:=true
```

Then set the initial pose by clicking on the `2D Pose Estimate` button in RViz2 and finally choose a goal position with the `Navigation2 Goal` button.
The robot will plan a trajectory and move to the pose you defined.

<img src="assets/tiago_navigation.gif" alt="TIAGo Navigation" width="800">
