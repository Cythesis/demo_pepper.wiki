## Description
This wiki documents the full process of how to install Pepper ROS components and get it working. By the end of this tutorial, you should be able to see ROS publishing sensors topics and be able to control robot via MoveIt.

## System
- Ubuntu 18.04
- ROS Melodic

## Step 1: Clone the packages
```
cd ~/catkin_ws/src
git clone https://github.com/ros-naoqi/naoqi_driver.git
git clone https://github.com/ros-naoqi/naoqi_bridge.git
git clone https://github.com/ros-naoqi/pepper_dcm_robot.git
git clone https://github.com/ros-naoqi/pepper_moveit_config.git
git clone https://github.com/ros-naoqi/pepper_robot
git clone https://github.com/ros-naoqi/pepper_virtual.git
git clone https://github.com/ros-naoqi/naoqi_dcm_driver.git
git clone https://github.com/Cythesis/demo_pepper.git
```
## Step 2: Install dependencies
```
sudo apt-get install ros-melodic-driver-base ros-melodic-move-base-msgs ros-melodic-octomap ros-melodic-octomap-msgs ros-melodic-camera-info-manager ros-melodic-camera-info-manager-py
sudo apt-get install ros-melodic-pepper-meshes
git clone https://github.com/ahornung/humanoid_msgs.git
cd ~/catkin_ws
rosdep install --from-paths src --ignore-src -r -y
catkin_make
```
## Step 3: Issues
### Issue 1: Installing pepper meshes
Issue: unable to click agree on installation.  
Fix: Use tab key to navigate choices

### Issue 2: ROS_Driver error
Issue: ROS_Driver is already registered.  
Fix: Ensure no ROS node is running in Pepper machine
```
ssh -X nao@<ROBOT_IP>
rosnode kill -a
```

### Issue 3: Audio error
Issue: Driver audio problem  
Fix: Inside /naoqi_driver/share/boot_config.json | set audio <enabled> parameter to false.

### Issue 4: Moveit error
Issue: Moveit plan successfully but does not move  
Fix: Inside /naoqi_dcm_driver/src/motion.cpp, replace Motion::writeJoints with:
```
void Motion::writeJoints(const std::vector <double> &joint_commands)
{
  try
  {
    motion_proxy_.async<void>("setAngles", joints_names_, joint_commands, 0.2f);
  }
  catch(const std::exception& e)
  {
    ROS_ERROR("Motion: Failed to set joints angles! \n\tTrace: %s", e.what());
  }
}
```

## Step 4: Launch test code

```
roslaunch demo_pepper moveit_planner.launch robot_ip:=<your_robot_ip>
```
After connected, topics will be published.
```
rostopic list
```
In rviz, you can control the hand, and set goal to random to experiment if it works.  
If you exit the code, Pepper arm will go limp, make sure to support it.