_The Khepera IV is a compact robot designed for any indoor lab application (table, lab floor)._  

&emsp; - [Khepera Official Website](https://www.k-team.com/khepera-iv)

![Khepera IV in Webots](./assets/khepera4.png)

Similarly to the TurtleBot3 Burger you can start the Khepera IV robot as well:
```bash
ros2 launch webots_ros2_core robot_launch.py \
    executable:=webots_differential_drive_node \
    node_parameters:=$(ros2 pkg prefix webots_ros2_examples --share)/resource/khepera4.yaml \
    world:=$(ros2 pkg prefix webots_ros2_examples --share)/worlds/khepera4_example.wbt
```

Or, if you want to have [`sensor_msgs/LaserScan`](https://github.com/ros2/common_interfaces/blob/master/sensor_msgs/msg/LaserScan.msg) topic you have to use a custom driver:
```bash
ros2 launch webots_ros2_core robot_launch.py \
    executable:=khepera_driver \
    package:=webots_ros2_examples \
    node_parameters:=$(ros2 pkg prefix webots_ros2_examples --share)/resource/khepera4.yaml \
    world:=$(ros2 pkg prefix webots_ros2_examples --share)/worlds/khepera4_example.wbt
```
