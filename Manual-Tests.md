## Clean-up
This will ensure there are no artefacts (nor files, nor environment variables) in the workspace.
In new terminal execute:
```bash
rm -rf {install,build}/webots_ros2* log
colcon build --packages-select $(colcon list -n | grep webots)
source install/local_setup.bash
```

## Launch Files
List of launch files that should be tested before release or merge to develop/master:

webots_ros2_epuck
```bash
# No movement, odometry should be shown in RViz
ros2 launch webots_ros2_epuck robot_with_tools_launch.py rviz:=true
```

webots_ros2_universal_robot
```bash
# Robot transformations should be shown in RViz
ros2 launch webots_ros2_universal_robot universal_robot_rviz_dynamic.launch.py

# Robot model should be shown in RViz
ros2 launch webots_ros2_universal_robot universal_robot_rviz.launch.py

# No movement
ros2 launch webots_ros2_universal_robot universal_robot_multiple.launch.py
ros2 launch webots_ros2_universal_robot universal_robot.launch.py
```

webots_ros2_demos
```bash
# Robots should move the can
ros2 launch webots_ros2_demos armed_robots.launch.py
```

webots_ros2_examples
```bash
# No movement (publishes range and subscribes to `/cmd_vel`)
ros2 launch webots_ros2_examples example.launch.py
```

webots_ros2_tiago
```bash
# No movement (implements `WebotsDifferentialDriveNode`)
ros2 launch webots_ros2_tiago tiago.launch.py rviz:=true
```

webots_ros2_abb
```bash
# No movement (implements `TrajectoryFollower`)
ros2 launch webots_ros2_abb abb_irb4600.launch.py
```