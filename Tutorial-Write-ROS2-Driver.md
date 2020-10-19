ROS drivers are considered to be ROS nodes that have a tight interaction with a robot (physical or simulated).
Therefore, in the further text, we will explain how to create a ROS2 node that tightly interacts with the simulated robot in Webots.

## Universal Launcher
In `webots_ros2_core` package, we provide `robot_launch.py` launcher that should automatically create ROS2 services and topics based on Webots' robot description (popularly called [ROSification](https://roscon.ros.org/2013/wp-content/uploads/2013/06/ROSCon2013_rosify_robot.pdf)).
It is enough to provide path to Webots world file with the robot inside, for example:
```
ros2 launch webots_ros2_core robot_launch.py \
    world:=$(ros2 pkg prefix webots_ros2_universal_robot --share)/worlds/universal_robot_rviz.wbt
```
This command will run Webots with [UR5](https://cyberbotics.com/doc/guide/ure) and publish joint state positions, transformations, and robot description.

> Do not get confused by `$(ros2 pkg prefix webots_ros2_universal_robot --share)` as it will simply return path to share directory of `webots_ros2_universal_robot` package. Alternatively, you can specify absolute path to `universal_robot_rviz.wbt` file.

Similarly, you can try with more complex example like TIAGo++:
```
ros2 launch webots_ros2_core robot_launch.py \
    world:=$(ros2 pkg prefix webots_ros2_tiago --share)/worlds/tiago++_example.wbt
```

To run more exhaustive list of `robot_launch.py` arguments you can use `--show-args` argument:
```
ros2 launch webots_ros2_core robot_launch.py --show-arguments
```



## Custom Launcher File and Driver
In case a Webots device is not covered by the universal launcher or you prefer to create a ROS interface differently you can build your ROS2 driver from scratch.
First, make sure you have created a new ROS2 package and call it `my_webots_driver` (you can check ROS' tutorial given [here](https://index.ros.org/doc/ros2/Tutorials/Creating-Your-First-ROS2-Package/)).
After the package is ready, you can create a driver, e.g. `/my_webots_driver/my_webots_driver/driver.py` and populate it with the following content:

```Python
import rclpy
from webots_ros2_core.webots_node import WebotsNode


class MyWebotsDriver(WebotsNode):
    def __init__(self, args):
        super().__init__('my_webots_driver', args=args)


def main(args=None):
    rclpy.init(args=args)
    my_webots_driver = MyWebotsDriver(args=args)
    rclpy.spin(my_webots_driver)
    my_webots_driver.destroy()
    rclpy.shutdown()


if __name__ == '__main__':
    main()

```
Notice that you have to inherit `WebotsNode` which contains basic functionality that allows interaction with a robot in Webots.
Also, you need to create a launch file `/my_webots_driver/launch/robot_launch.py` with the minimal content as following:
```Python
import os
from launch.actions import IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch import LaunchDescription
from ament_index_python.packages import get_package_share_directory


def generate_launch_description():
    webots = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(get_package_share_directory('webots_ros2_core'), 'launch', 'robot_launch.py')
        ),
        launch_arguments=[
            ('package', 'my_webots_driver'),
            ('executable', 'driver'),
            ('world', path_to_webots_world_file),
        ]
    )

    return LaunchDescription([
        webots
    ])
```
The purpose of the launch file is to start Webots, your driver for Webots and to make sure everything is stopped once Webots closed.
Then, make sure the driver and the launch file are added to `setup.py`, run `colcon build` and your launch file should be ready to be executed:
```
ros2 launch my_webots_driver robot_launch.py
```
To extend the ROS interface you should go back to `/my_webots_driver/launch/robot_launch.py` and implement more features.
For example, in order to add a basic support for [DistanceSensor](https://cyberbotics.com/doc/reference/distancesensor) `MyWebotsDriver` class can be extended as follows:
```Python
class MyWebotsDriver(WebotsNode):
    def __init__(self, args):
        super().__init__('my_webots_driver', args=args)
        self.sensor = self.robot.getDistanceSensor('my_distance_sensor')
        self.sensor.enable(self.timestep)
        self.sensor_publisher = self.create_publisher(Range, '/my_distance_sensor', 1)
        self.create_timer(self.timestep * 1e-3, self.publish_sensor_data)

    def publish_sensor_data(self)
        msg = Range()
        msg.header.stamp = self.get_clock().now().to_msg()
        msg.header.frame_id = 'my_distance_sensor'
        msg.field_of_view = self.sensor.getAperture()
        msg.min_range = self.sensor.getMinValue()
        msg.max_range = self.sensor.getMaxValue()
        msg.range = self.sensor.getValue()
        msg.radiation_type = Range.INFRARED
        self.sensor_publisher.publish(msg)
```

This example can work in conjunction automatic robot ROSification library provided by Webots.
Therefore, you can further extend the example above with `start_device_manager(self, config)`:
```Python
class MyWebotsDriver(WebotsNode):
    def __init__(self, args):
        super().__init__('my_webots_driver', args=args)
        self.start_device_manager({
            'my_distance_sensor': {
                'disable': True
            }
        })
        self.sensor = self.robot.getDistanceSensor('my_distance_sensor')
        self.sensor.enable(self.timestep)
        self.sensor_publisher = self.create_publisher(Range, '/my_distance_sensor', 1)
        self.create_timer(self.timestep * 1e-3, self.publish_sensor_data)

    def publish_sensor_data(self)
        msg = Range()
        msg.header.stamp = self.get_clock().now().to_msg()
        msg.header.frame_id = 'my_distance_sensor'
        msg.field_of_view = self.sensor.getAperture()
        msg.min_range = self.sensor.getMinValue()
        msg.max_range = self.sensor.getMaxValue()
        msg.range = self.sensor.getValue()
        msg.radiation_type = Range.INFRARED
        self.sensor_publisher.publish(msg)
```
and Webots will automatically create a ROS interface for other devices (other than `my_distance_sensor`) available in the robot.