A car simulation example based on [Tesla Model 3](https://www.tesla.com/model3).

> Available from webots_ros2 1.0.6

![](assets/tesla.png)

Run the example:
```bash
ros2 launch webots_ros2_tesla robot_launch.py
```

In the example, there is a `lane_follower` node that consumes images from the camera, detects the lane, and publishes steering commands (type `ackermann_msgs/AckermannDrive`) to the car.
