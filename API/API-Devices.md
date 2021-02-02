> **Note:** _Do not edit these wiki pages as they are automatically generated from the Python docstrings._
If you edit them, your changes will be lost.
Instead, you should edit the Python files or the \*.rst files.

We created a collection of Python modules that read a Webots node description and create a suitable ROS2 interface.

## Robot Device

Robot device.


### class webots_ros2_core.devices.robot_device.RobotDevice(node, device_key, wb_device, params=None)
Bases: `webots_ros2_core.devices.device.Device`

ROS2 wrapper for Webots Robot node.

Creates suitable ROS2 interface based on Webots [Robot]([https://cyberbotics.com/doc/reference/robot](https://cyberbotics.com/doc/reference/robot)) node.

It allows the following functinalities:
- Updates robot_description parameter of robot_state_publisher node based on obtained URDF.


* **Parameters**

    
    * **node** (*WebotsNode*) – The ROS2 node.


    * **device_key** (*str*) – Unique identifier of the device used for configuration.


    * **wb_device** (*Robot*) – Webots node of type Robot.


Kwargs:

    params (dict): Dictionary with configuration options in format of:

    ```
    dict: {
        'publish_robot_description': bool,  # Whether to publish robot description (default True)
        'publish_base_footprint': bool,     # Whether to publish `base_footprint` link (default False)
    }
    ```

## LED Device

LED device.


### class webots_ros2_core.devices.led_device.LEDDevice(node, device_key, wb_device, params=None)
Bases: `webots_ros2_core.devices.device.Device`

ROS2 wrapper for Webots LED node.

Creates suitable ROS2 interface based on Webots [LED]([https://cyberbotics.com/doc/reference/led](https://cyberbotics.com/doc/reference/led)) node instance:

It allows the following functinalities:
- Subscribes to std_msgs/Int32 and controls LEDs on the robot


* **Parameters**

    
    * **node** (*WebotsNode*) – The ROS2 node.


    * **device_key** (*str*) – Unique identifier of the device used for configuration.


    * **wb_device** (*LED*) – Webots node of type LED.


Kwargs:

    params (dict): Dictionary with configuration options in format of:

    ```
    dict: {
        'topic_name': str,  # ROS topic name (default will generated from the sensor name)
    }
    ```

## SensorDevice

Webots generic sensor device wrapper for ROS2.


### class webots_ros2_core.devices.sensor_device.SensorDevice(node, device_key, wb_device, params=None)
Bases: `webots_ros2_core.devices.device.Device`

ROS2 wrapper for Webots sensor nodes.


* **Parameters**

    
    * **node** (*WebotsNode*) – The ROS2 node.


    * **device_key** (*str*) – Unique identifier of the device used for configuration.


    * **wb_device** (*Device*) – Webots device node.


Kwargs:

    params (dict): Dictionary with configuration options in format of:

    ```
    dict: {
        'topic_name': str,      # ROS topic name (default will generated from the sensor name)
        'timestep': int,        # Publish period in ms (default is equal to robot's timestep)
        'disable': bool,        # Whether to create ROS interface for this sensor (default false)
        'always_publish': bool, # Publish even if there are no subscribers (default false)
        'frame_id': str,        # Value for `header.frame_id` field (default is the same as device name)
    }
    ```

### Lidar Device

Lidar device.


### class webots_ros2_core.devices.lidar_device.LidarDevice(node, device_key, wb_device, params=None)
Bases: `webots_ros2_core.devices.sensor_device.SensorDevice`

ROS2 wrapper for Webots Lidar node.

Creates suitable ROS2 interface based on Webots [Lidar]([https://cyberbotics.com/doc/reference/lidar](https://cyberbotics.com/doc/reference/lidar)) node instance:

It allows the following functinalities:
- Publishes range measurements of type sensor_msgs/LaserScan if 2D Lidar is present
- Publishes range measurements of type sensor_msgs/PointCloud2 if 3D Lidar is present


* **Parameters**

    
    * **node** (*WebotsNode*) – The ROS2 node.


    * **device_key** (*str*) – Unique identifier of the device used for configuration.


    * **wb_device** (*Lidar*) – Webots node of type Lidar.


Kwargs:

    params (dict): Inherited from SensorDevice + the following:

    ```
    dict: {
        'noise': int,       # Maximum sensor noise used to compensate the maximum range (default 0.01)
        'timestep': int,    # Publish period in ms (default 128ms)
    }
    ```

### Camera Device

Camera device.


### class webots_ros2_core.devices.camera_device.CameraDevice(node, device_key, wb_device, params=None)
Bases: `webots_ros2_core.devices.sensor_device.SensorDevice`

ROS2 wrapper for Webots Camera node.

Creates suitable ROS2 interface based on Webots [Camera]([https://cyberbotics.com/doc/reference/camera](https://cyberbotics.com/doc/reference/camera)) node instance:

It allows the following functinalities:
- Publishes raw image of type sensor_msgs/Image
- Publishes intrinsic camera parameters of type sensor_msgs/CameraInfo (latched topic)


* **Parameters**

    
    * **node** (*WebotsNode*) – The ROS2 node.


    * **device_key** (*str*) – Unique identifier of the device used for configuration.


    * **wb_device** (*Camera*) – Webots node of type Camera.


Kwargs:

    params (dict): Inherited from SensorDevice

### RangeFinder Device

### Distance Sensor Device

Webots DistanceSensor device wrapper for ROS2.


### class webots_ros2_core.devices.distance_sensor_device.DistanceSensorDevice(node, device_key, wb_device, params=None)
Bases: `webots_ros2_core.devices.sensor_device.SensorDevice`

ROS2 wrapper for Webots DistanceSensor node.

Creates suitable ROS2 interface based on Webots [DistanceSensor]([https://cyberbotics.com/doc/reference/distancesensor](https://cyberbotics.com/doc/reference/distancesensor)) node.

It allows the following functinalities:
- Publishes range measurements of type sensor_msgs/Range


* **Parameters**

    
    * **node** (*WebotsNode*) – The ROS2 node.


    * **device_key** (*str*) – Unique identifier of the device used for configuration.


    * **wb_device** (*DistanceSensor*) – Webots node of type DistanceSensor.


Kwargs:

    params (dict): Inherited from SensorDevice

### IMU Device

Webots Accelerometer, Gyro and InertialUnit devices wrapper for ROS2.


### class webots_ros2_core.devices.imu_device.ImuDevice(node, device_key, wb_device, params=None)
Bases: `webots_ros2_core.devices.sensor_device.SensorDevice`

ROS2 wrapper for Webots Accelerometer, Gyro and InertialUnit node.

Creates suitable ROS2 interface based on Webots
[Accelerometer]([https://cyberbotics.com/doc/reference/accelerometer](https://cyberbotics.com/doc/reference/accelerometer)),
[Gyro]([https://cyberbotics.com/doc/reference/gyro](https://cyberbotics.com/doc/reference/gyro)) and
[InertialUnit]([https://cyberbotics.com/doc/reference/inertialunit](https://cyberbotics.com/doc/reference/inertialunit)) node instances:

It allows the following functinalities:
- Combines readings from Accelerometer, Gyro and InertialUnit to ROS topic of type sensor_msgs/Imu


* **Parameters**

    
    * **node** (*WebotsNode*) – The ROS2 node.


    * **device_key** (*str*) – Unique identifier of the device used for configuration.


    * **wb_devices** (*array*) – Webots nodes in the following orderd, Accelerometer, Gyro and InertialUnit.
    If device is not available None should be put.


Kwargs:

    params (dict): Inherited from SensorDevice

### Light Sensor Device

Webots LightSensor device wrapper for ROS2.


### class webots_ros2_core.devices.light_sensor_device.LightSensorDevice(node, device_key, wb_device, params=None)
Bases: `webots_ros2_core.devices.sensor_device.SensorDevice`

ROS2 wrapper for Webots LightSensor node.

Creates suitable ROS2 interface based on Webots [LightSensor]([https://cyberbotics.com/doc/reference/lightsensor](https://cyberbotics.com/doc/reference/lightsensor)) node.

It allows the following functinalities:
- Publishes range measurements of type sensor_msgs/Illuminance


* **Parameters**

    
    * **node** (*WebotsNode*) – The ROS2 node.


    * **device_key** (*str*) – Unique identifier of the device used for configuration.


    * **wb_device** (*LightSensor*) – Webots node of type LightSensor.


Kwargs:

    params (dict): Inherited from SensorDevice
