Check the [Tutorials in the official ROS documentation](https://docs.ros.org/en/iron/Tutorials/Advanced/Simulators/Webots/Simulation-Webots.html) for more details about `webots_ros2` installation methods for Linux, Windows and macOS.

Other tutorials on how to create custom Webots - ROS 2 simulations and other more advanced tools can be found in the [official ROS 2 documentation](https://docs.ros.org/en/iron/Tutorials/Advanced/Simulators/Webots/Simulation-Webots.html).

This wiki gives you a minimal set of instructions to run example packages.
It also contains references to nodes and plugins available in the driver interface.
More complete and detailed instructions and explanations are given in tutorials of the offical ROS documentation.

## Installation
```sh
$ mkdir -p webots_ws/src
$ cd webots_ws/src
$ rosdep update
$ git clone --recurse-submodules https://github.com/cyberbotics/webots_ros2.git
$ cd ..
$ rosdep install --from-paths src --ignore-src --rosdistro ${ROS_DISTRO} -y
$ colcon build --symlink-install
```
then setup
```sh
$ source /opt/ros/${ROS_DISTRO}/setup.bash
$ source install/setup.bash
```


## Try the Demos

There are many examples shipped within the `webots_ros2` package, but you can try for example: 
```bash
ros2 launch webots_ros2_universal_robot multirobot_launch.py
```

> **ROS2 Environment**: Make sure your ROS2 environment is sourced (`source /opt/ros/$ROS_DISTRO/setup.bash`).

> **Webots Installation**: If you don't have the correct version of Webots installed the package will offer an automatic installation. In that case, you will need to re-run the command once Webots is installed and configured. This is only possible on Linux and Windows.

This command will launch Webots simulation with two robotics arms, ABB and UR5e, moving cans.

![](./assets/armed_robots.gif)

More instructions on other examples are available in the `Examples` section: https://github.com/cyberbotics/webots_ros2/wiki/Examples
