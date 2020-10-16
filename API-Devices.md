# Devices

## Device

# Robot Device

# LED Device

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

## Lidar Device

# Camera Device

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

# Distance Sensor Device

# IMU Device

# Light Sensor Device
