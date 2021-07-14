_TurtleBot3 is a small, affordable, programmable, ROS-based mobile robot for use in education, research, hobby, and product prototyping._  
&emsp; - [ROBOTIS](https://emanual.robotis.com/docs/en/platform/turtlebot3/overview/)


![TurtleBot3 Burger in Webots](./assets/turtlebot3_burger.png)

```bash
ros2 launch webots_ros2_turtlebot robot_launch.py
```

<details>
<summary>before webots_ros2 1.0.3</summary>

```bash
ros2 launch webots_ros2_core robot_launch.py \
    executable:=webots_differential_drive_node \
    node_parameters:=$(ros2 pkg prefix webots_ros2_examples --share)/resource/turtlebot3_burger.yaml \
    world:=$(ros2 pkg prefix webots_ros2_examples --share)/worlds/turtlebot3_burger_example.wbt
```
</details>

### Related Tutorials
You may find the following tutorials useful:
- [SLAM with TurtleBot3](SLAM-with-TurtleBot3)
- [Navigation with TurtleBot3](Navigate-TurtleBot3)