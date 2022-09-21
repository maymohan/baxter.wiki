## System Requirements:
- OS: Ubuntu 20.04
- ROS:Noetic Ninjemys
- Python version: 3.8

## Robot and Workstation Setup
- Set up your Baxter Robot as per [these instructions](https://sdk.rethinkrobotics.com/wiki/Baxter_Setup). Networking can be setup according to [these instructions](https://sdk.rethinkrobotics.com/wiki/Networking). Once you install Ubuntu 20.04 on your workstation, follow the instructions provided on this page.
- Install ROS: Follow the steps described on the [ROS website](http://wiki.ros.org/noetic/Installation/Ubuntu).

## SDK Setup
These instructions have been adapted from [Rethink's Instructions](https://sdk.rethinkrobotics.com/wiki/Workstation_Setup) for older ROS versions.

### ROS Workspace Setup
- Create your ROS workspace if you have not already done so:
```
mkdir -p ~/ros_ws/src
```
- Source your workspace and build workspace. I recommend adding this to your bashrc if you use it frequently.
```
source /opt/ros/noetic/setup.bash
```
- Build and install

```
cd ~/ros_ws
catkin_make
catkin_make install
```

### Install Dependencies
- Install ROS dependencies to help manage workspaces
```
sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential ros-noetic-control-msgs
```
- Initialize rosdep
```
sudo rosdep init
rosdep update
```

### Install Baxter SDK 
- Change directory to the source folder of your ros workspace
```
cd ~/ros_ws/src/
```
- I recommend making a directory for all baxter related packages here
```
mkdir baxter
```
- Go into this folder. At the end of this step, you are in the folder ~/ros_ws/src/baxter
```
cd baxter
```
- Install the SDK
```
wstool init .
```
```
wstool merge https://raw.githubusercontent.com/maymohan/baxter/master/baxter_sdk.rosinstall
```
```
wstool update
```
- Make sure that you source your workspace if you have not already done so (or if it is not in your bashrc)
```
source /opt/ros/noetic/setup.bash
```
- Build and install
```
cd ~/ros_ws
catkin_make
catkin_make install
```

### Configure Baxter Communication

This section is a condensed version of the instructions on Step 6 of [this page](https://sdk.rethinkrobotics.com/wiki/Workstation_Setup). The baxter.sh script is a convenient script to setup ROS with Baxter.
- Go to your ROS workspace
```
cd ~/ros_ws
```
- Download the baxter.sh script
```
wget https://github.com/maymohan/baxter/raw/master/baxter.sh
chmod u+x baxter.sh
```
- Edit the baxter.sh shell script
```
gedit baxter.sh
```
- Edit the 'baxter_hostname' field. Baxter's hostname is defaulted as the robot's serial number. The serial number can be located on the back of the robot, next to the power button.

Alternatively, you can find your robot's hostname by plugging a USB keyboard into the back of Baxter and pressing Ctrl+Alt+F3.
```
# Specify Baxter's hostname
**baxter_hostname="baxter_hostname.local"**
```
- Edit the 'your_ip' field. Modify where 'your_ip' is the IP address of your PC.
```
**your_ip="192.168.XXX.XXX"**
```
- Alternatively, you can use the hostname of your development PC (only if not using 'your_ip'). This hostname must be resolvable to Baxter. 
```
***your_hostname="my_computer.local***
```
- Verify that the the 'ros_version' field matches the ROS version you are running. This field will default to "noetic".
```
***ros_version="noetic"***
```
- Save and close baxter.sh script

### Initialize your SDK environment

Sourcing the baxter.sh script from the root of your catkin/ros workspace:
```
cd ~/ros_ws
. baxter.sh
```
### Verify Environment

Run:
```
env | grep ROS
```
The important fields at this point:

* ROS_MASTER_URI - This should now contain your robot's hostname.
* ROS_IP - This should contain your workstation's IP address.

or

* ROS_HOSTNAME - If not using the workstation's IP address, the ROS_HOSTNAME field should contain your PC's hostname. Otherwise, this field should not be available. 