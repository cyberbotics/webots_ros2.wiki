## Install `webots_ros2`

On macOS, a solution based on UTM virtual machines allows to improve the user experience with ROS 2 compared to native macOS installation, as it allows to run ROS in a Linux environment. The Virtual Machine (VM) is responsible to run all the ROS part (including RViz) and connects to the host machine through TCP connection to start Webots and benefit from native hardware acceleration. A shared folder allows to transfer the world and other resource files.

The following steps explain how to create the VM image with the installation of the `webots_ros2` released package. It is also possible to install from sources. In [Pre-compiled Images](#pre-compiled-images) section, you can find already configured images for every release of Webots (starting from R2023a) to download.
 
### Create the VM image
Install UTM on your macOS machine. The link can be found on the [official UTM website](https://mac.getutm.app/).

Download the .iso image of [Ubuntu 22.04](https://cdimage.ubuntu.com/jammy/daily-live/current/) for Humble and Rolling or [Ubuntu 20.04](https://cdimage.ubuntu.com/focal/daily-live/pending/) for Foxy. Be sure to download the image corresponding to your CPU architecture.

In the UTM software:
* Create a new image and choose `Virtualize` option. 
* Select the ISO image you have downloaded in the `Boot ISO Image`. 
* Leave all hardware parameters as default (including the disabled hardware acceleration).
* In the `Shared Directory` window, select a folder that will be used by `webots_ros2` to transfer all the Webots assets to the host. In this example, the selected folder is `/Users/username/shared`.
* Leave all the remaining parameters as default.
* Start the VM. Note that you can select another shared folder each time you start the VM.
* During the first launch of the VM, install Ubuntu and choose a username for your account. In this example, the username is `ubuntu`.
* Once Ubuntu is installed, close the VM, remove the iso image from the CD/DVD field and restart the VM.

### Prepare the environment
In this section, ROS 2 is installed and the shared folder is configured.

* Open a terminal and install the ROS 2 distribution you need by following the instructions on the official ROS website:
  * [Humble](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html).
  * [Rolling](https://docs.ros.org/en/rolling/Installation/Ubuntu-Install-Debians.html).
  * [Foxy](https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html).
* Create a folder in the VM to use as shared folder. In this example, the shared folder in the VM is `/home/ubuntu/shared`.

* /etc/fabs
* WEBOTS_SHARED_FOLDER (advise to add to .bashrc)

### Install the package
If you want to install the package from sources, you can skip this section and directly follow the steps in the next one.

```bash
# Install released package
```

### Install the package from sources
If you installed the official released package in the previous section, you can skip this one.

```bash
# Install git

# Install from sources (see other pages)
```

## Launch demos

Installation is done, remains each time the VM is restarted. 

Apply steps as in Docker solution.

Add WEBOTS_SHARED_FOLDER if not in .bashrc

## Pre-compiled Images

Give link to R2023a image.

WEBOTS_SHARED_FOLDER is not set -> should be set to host:/home/ubuntu/shared
