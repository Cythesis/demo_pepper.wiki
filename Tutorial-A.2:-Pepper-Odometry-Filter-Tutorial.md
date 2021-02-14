## Description
This tutorial goes through how to fuse odometry and IMU using robot_localization package. robot_localization package allows mixing of any sensor information into a more stable and exact localization data by using Kalman Filters.

## Step 1: Install or clone the robot localization package
```
sudo apt-get install ros-melodic-robot-localization
```
Or:
```
cd ~/catkin_ws/src
git clone https://github.com/cra-ros-pkg/robot_localization.git
```
And:
```
cd ~/catkin_ws
rosdep install --from-paths src --ignore-src -r -y
catkin_make
```
## Step 2: Edit the yaml file from config folder
Example yaml format can be found [here](https://github.com/ros-agriculture/tractor_localization/blob/master/params/gps_imu_localization.yaml)
Core parameters includes:
```
frequency: 50
two_d_mode: true
publish_tf: false
odom_frame: odom           
base_link_frame: base_link  
world_frame: odom 

odom0: /naoqi_driver/odom
odom0_config: [false, false, false,
               false, false, false,
               true, true, false,
               false, false, true,
               false, false, false]
odom0_differential: false

imu0: /naoqi_driver/imu/base
imu0_config: [false, false, false,
              false,  false,  false,
              false, false, false,
              false,  false,  true,
              true,  true,  false]
imu0_differential: false
```
The order of odom and imu config booleans are:   
X,Y,Z,  
roll,pitch,yaw,  
X˙,Y˙,Z˙,  
roll˙,pitch˙,yaw˙,  
X¨,Y¨,Z¨.   
In this example, we are fusing X and Y velocity and the yaw velocity.
