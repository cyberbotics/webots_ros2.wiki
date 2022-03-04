# The Ros2Supervisor node (develop branch)

In order to expand the field of possibilities for his interface with ROS 2, Webots has developed a new custom ROS 2 node named `Ros2Supervisor`. As the name suggests, this ROS 2 node is controlling a Supervisor robot that is automatically added to every simulation launched by the [WebotsLauncher](Tutorial-Creating-a-Custom-Package#launch-file) process.

This node enables Webots to propose new features, which will be documented as they are implemented on this page.

> Note: The `/clock` topic that was published by the `webots_ros2_driver` node is now published by `Ros2Supervisor`.

## List of features

You can found below the features related to the `Ros2Supervisor` node:

 - [Import your URDF robot in Webots](Tutorial-Ros2Supervisor-Import-Urdf-Robot)
 - [Refresh your URDF robot in a running simulation](Tutorial-Ros2Supervisor-Refresh-Urdf-Robot)