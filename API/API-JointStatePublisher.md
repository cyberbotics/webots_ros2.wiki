> **Note:** _Do not edit these wiki pages as they are automatically generated from the Python docstrings._
If you edit them, your changes will be lost.
Instead, you should edit the Python files or the \*.rst files.

Joint state publisher.


### class webots_ros2_core.joint_state_publisher.JointStatePublisher(robot, jointPrefix, node)
Bases: `object`

Publishes joint states.

Discovers all joints with positional sensors and publishes corresponding ROS2 messages of type
[sensor_msgs/JointState]([https://github.com/ros2/common_interfaces/blob/master/sensor_msgs/msg/JointState.msg](https://github.com/ros2/common_interfaces/blob/master/sensor_msgs/msg/JointState.msg)).


* **Parameters**

    
    * **robot** (*WebotsNode*) – Webots Robot node.


    * **jointPrefix** (*str*) – Prefix to all joint names.


    * **node** (*Node*) – ROS2 node.



#### publish()
Publish the ‘joint_states’ topic with up to date value.
