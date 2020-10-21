> **Note:** _Do not edit these wiki pages as they are automatically generated from the Python docstrings._
If you edit them, your changes will be lost.
Instead, you should edit the Python files or the \*.rst files.

Base node class.


### class webots_ros2_core.webots_node.WebotsNode(name, args=None, enableTfPublisher=False, enableJointState=False)
Bases: `object`

Extends ROS2 base node to provide integration with Webots.


* **Parameters**

    
    * **name** (*WebotsNode*) – Webots Robot node.


    * **args** (*dict*) – Arguments passed to ROS2 base node.


    * **enableTfPublisher** (*bool*) – Enable tf2 publisher (deprecated, use robot_state_publisher with URDF instead).


    * **enableJointState** (*bool*) – Use JointStatePublisher to publish ROS2 messages of type
    [sensor_msgs/JointState]([https://github.com/ros2/common_interfaces/blob/master/sensor_msgs/msg/JointState.msg](https://github.com/ros2/common_interfaces/blob/master/sensor_msgs/msg/JointState.msg)).



#### start_device_manager(config=None)
Start automatic ROSification of Webots devices available in the robot.

Kwargs:

    config (dict): Dictionary of properties in format:

    ```
    {
        [device_name]: {
            [property_name]: [property_value]
        }
    }
    ```


### class webots_ros2_core.webots_differential_drive_node.WebotsDifferentialDriveNode(name, args, wheel_distance=0, wheel_radius=0, left_joint='left wheel motor', right_joint='right wheel motor', left_encoder='left wheel sensor', right_encoder='right wheel sensor', command_topic='/cmd_vel', odometry_topic='/odom', odometry_frame='odom', robot_base_frame='base_link')
Bases: `webots_ros2_core.webots_node.WebotsNode`

Extends WebotsNode to allow easy integration with differential drive robots.


* **Parameters**

    
    * **name** (*WebotsNode*) – Webots Robot node.


    * **args** (*dict*) – Arguments passed to ROS2 base node.


    * **wheel_distance** (*float*) – Distance between two wheels (axle length) in meters.


    * **wheel_radius** (*float*) – Radius of both wheels in meters.


    * **left_joint** (*str*) – Name of motor associated with left wheel.


    * **right_joint** (*str*) – Name of motor associated with right wheel.


    * **left_encoder** (*str*) – Name of encoder associated with left wheel.


    * **right_encoder** (*str*) – Name of encoder associated with right wheel.


    * **command_topic** (*str*) – Name of topic to which
    [geometry_msgs/Twist]([https://github.com/ros2/common_interfaces/blob/master/geometry_msgs/msg/Twist.msg](https://github.com/ros2/common_interfaces/blob/master/geometry_msgs/msg/Twist.msg))
    the node is subscribed to.


    * **odometry_topic** (*str*) – Name of topic to which
    [nav_msgs/Odometry]([https://github.com/ros2/common_interfaces/blob/master/nav_msgs/msg/Odometry.msg](https://github.com/ros2/common_interfaces/blob/master/nav_msgs/msg/Odometry.msg))
    messages are published.


    * **odometry_frame** (*str*) – Name of odometry frame.


    * **robot_base_frame** (*str*) – Name of robot’s base link.



### class webots_ros2_core.webots_robotic_arm_node.WebotsRoboticArmNode(name, args, prefix='')
Bases: `webots_ros2_core.webots_node.WebotsNode`

Extends WebotsNode to allow easy integration with robotic arms.


* **Parameters**

    
    * **name** (*WebotsNode*) – Webots Robot node.


    * **args** (*dict*) – Arguments passed to ROS2 base node.


    * **prefix** (*str*) – Prefix passed to JointStatePublisher.
