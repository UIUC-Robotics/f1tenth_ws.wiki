
# Base workspace for F1Tenth Platform

## Setup
###  Clone Workspace
    git clone https://github.com/UIUC-Robotics/f1tenth_ws.git
    cd f1tenth_ws
    git submodule update --init --recursive 
### Dependencies

Install ros package dependencies using rosdep

    cd F1-TENTH-WORKSPACE-AND-STARTER-CODE
    sudo rosdep init
    rosdep update
    rosdep install --from-paths src/f1tenth_* --ignore-src -r 

you also will need
    
    sudo apt install ros-${ROS_DISTRO}-asio-cmake-module \
    ros-${ROS_DISTRO}-serial-driver \
    ros-${ROS_DISTRO}-vision-opencv

### Build your ROS2 workspace
```
cd f1tenth_ws;
colcon build --symlink-install
```
### Connect to Vicon using Motion Capture Tracking
1. Ensure the motion_capture_tracking package is in your src folder.
```
ros2 launch motion_capture_tracking launch_3d_pose_publisher.py
```


### Preinstalled Dependencies
- [librealsense sdk-v2.56.3](https://github.com/IntelRealSense/librealsense/blob/v2.56.3/doc/installation.md)

# Run PurePursuit example code
```
# This will launch Joy Teleop + motion capture system
ros2 launch f1tenth_control pure_pursuit.launch.py 
```