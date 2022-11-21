This guide redirects you to the complete set of instructions on how to install `webots_ros2` (official distributed package and from sources) and on how to launch the demos on each supported platforms (Linux, Windows and macOS).

## Webots Installation
Webots is a prerequisite to use the `webots_ros2` package.
It can be downloaded from the [Github repository](https://github.com/cyberbotics/webots/releases/latest) or built from [the sources](https://github.com/cyberbotics/webots/wiki).

Alternatively, you can also let `webots_ros2` download Webots automatically. This option appears when you launch a demo of the package and no Webots installation is found. This automatic installation is only supported on Linux and Windows.

### Multiple Installations of Webots
If you have more than one installation of Webots, ROS2 will look for Webots at the following locations (in this order):
1. If the `ROS2_WEBOTS_HOME` environment variable is set, ROS2 will use the Webots in this folder, regardless of its version.
2. If the `WEBOTS_HOME` environment variable is set, ROS2 will use the Webots in this folder, regardless of its version.
3. If none of the previous points is set/installed ROS2 will look for Webots in the default installation paths for a compatible version:
    * **Linux**: `/usr/local/webots` and `/snap/webots/current/usr/share/webots`.
    * **Windows Subsystem for Linux (WSL)**: `C:\Program Files\Webots`.
    * **macOS**: `WEBOTS_HOME` must be set for the local simulation server to work. See the instructions about macOS below for more details.
4. If Webots couldn't be found, `webots_ros2` will show a window and offer automatic Webots installation of the last compatible version (only on Linux and Windows).

### Installation instructions
The installation guides for every platform can be found below:
- [Linux Installation Guide](Linux-Installation-Guide)
- [Windows Installation Guide](Windows-Installation-Guide)
- [macOS Installation Guide](macOS-Installation-Guide)
