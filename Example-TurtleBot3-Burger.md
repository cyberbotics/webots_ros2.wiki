_TurtleBot3 is a small, affordable, programmable, ROS-based mobile robot for use in education, research, hobby, and product prototyping._
&emsp; - [ROBOTIS](https://emanual.robotis.com/docs/en/platform/turtlebot3/overview/)


![TurtleBot3 Burger in Webots](./assets/turtlebot3_burger.png)

```bash
ros2 launch webots_ros2_turtlebot robot_launch.py
```
In a second terminal launch [teleop_twist_keyboard](https://index.ros.org/p/teleop_twist_keyboard/github-ros2-teleop_twist_keyboard/) with:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

In order to control the robot.

### Related Examples
You may find the following examples useful:
- [SLAM with TurtleBot3](SLAM-with-TurtleBot3)
- [Navigation with TurtleBot3](Navigate-TurtleBot3)