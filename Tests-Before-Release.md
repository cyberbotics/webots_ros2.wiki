## Clean-up
The clean-up will ensure there are no artifacts (nor files, nor environment variables) in the workspace.
In the new terminal execute:
```bash
wget -O /tmp/webots.deb https://github.com/cyberbotics/webots/releases/download/R2020b/webots_2020b_amd64.deb
sudo apt install /tmp/webots.deb

git clone -b [branch] --recurse-submodules https://github.com/cyberbotics/webots_ros2 src/webots_ros2
rm -rf {install,build}/webots_ros2* log
colcon build --packages-select $(colcon list -n | grep webots)
source install/local_setup.bash


export WEBOTS_HOME=/usr/local/webots
export ROS2_WEBOTS_HOME=${WEBOTS_HOME}
```

## Launch Files
List of launch files that should be tested before release or merge to develop/master:

**webots_ros2_epuck**
```bash
# RViz should show allow navigation
ros2 launch webots_ros2_epuck robot_with_tools_launch.py rviz:=true nav:=true

# RViz should allow mapping process (you can move the robot to see the effect)
ros2 launch webots_ros2_epuck robot_with_tools_launch.py rviz:=true mapper:=true

# It should let you navigate in Rat's Life map
ros2 launch webots_ros2_epuck rats_life_launch.py use_sim_time:=true

# It should start moving autonomously around while creating a map
ros2 launch webots_ros2_epuck rats_life_waypoints_launch.py use_sim_time:=true
```

**webots_ros2_universal_robot**
```bash
# Robot transformations should be shown in RViz
ros2 launch webots_ros2_universal_robot universal_robot_rviz_dynamic.launch.py

# Robot model should be shown in RViz
ros2 launch webots_ros2_universal_robot universal_robot_rviz.launch.py

# No movement
ros2 launch webots_ros2_universal_robot universal_robot_multiple.launch.py
ros2 launch webots_ros2_universal_robot universal_robot.launch.py
```

**webots_ros2_demos**
```bash
# Robots should move the can
ros2 launch webots_ros2_demos armed_robots.launch.py
```

**webots_ros2_examples**
```bash
# No movement (publishes range and subscribes to `/cmd_vel`)
ros2 launch webots_ros2_examples example.launch.py


# TurtleBot3 Burger simulation and two controllers
ros2 launch webots_ros2_core robot_launch.py \
    executable:=webots_differential_drive_node \
    node_parameters:=$(ros2 pkg prefix webots_ros2_examples --share)/resource/turtlebot3_burger.yaml \
    world:=$(ros2 pkg prefix webots_ros2_examples --share)/worlds/turtlebot3_burger_example.wbt

export TURTLEBOT3_MODEL='burger'

ros2 launch turtlebot3_cartographer cartographer.launch.py \
    use_sim_time:=true

ros2 launch turtlebot3_navigation2 navigation2.launch.py \
    use_sim_time:=true \
    map:=$(ros2 pkg prefix webots_ros2_examples --share)/resource/turtlebot3_burger_example_map.yaml


# Khepera IV simulation
ros2 launch webots_ros2_core robot_launch.py \
    executable:=khepera_driver \
    package:=webots_ros2_examples \
    node_parameters:=$(ros2 pkg prefix webots_ros2_examples --share)/resource/khepera4.yaml \
    world:=$(ros2 pkg prefix webots_ros2_examples --share)/worlds/khepera4_example.wbt
```

**webots_ros2_tiago**
```bash
# No movement (implements `WebotsDifferentialDriveNode`)
ros2 launch webots_ros2_tiago tiago.launch.py rviz:=true

# No movement
ros2 launch webots_ros2_core robot_launch.py \
    executable:=webots_differential_drive_node \
    node_parameters:=$(ros2 pkg prefix webots_ros2_tiago --share)/resource/tiago.yaml \
    world:=$(ros2 pkg prefix webots_ros2_tiago --share)/worlds/tiago++_example.wbt
```

**webots_ros2_abb**
```bash
# No movement (implements `TrajectoryFollower`)
ros2 launch webots_ros2_abb abb_irb4600.launch.py
```