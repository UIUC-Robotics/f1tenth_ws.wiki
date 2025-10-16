
1. When to use Safety Mats?
> Safety mats are used only for aerial robots and need to be put away while using the cars in the Robotics arena
2. How to use the Jetson battery?
>    * Use the Powder in the bucket near the charger to put out Lithium fires.
>    * When not actively running the car in the arena plug into monitor and use power from wall outlet
>    * Jetson requires at least 12V supply and the battery needs to be swapped out every 30mins.
>    * Always charge jetson batteries immediately after use, they take a long time
>    * You Must Hear a click or battery could fly out. Put in main motor battery and lock in place using the pin.
>    * LIPOs must be attended at all times and put in bag when not in car
>    * Charge LIPOs on store mode if not in use for more than 3 days
>    * Batteries should not be charged overnight, put them away in fireproof bag when done with session
>    * Performance sometimes degrades as Jetson battery depletes
>    * Disconnect Jetson from battery mount otherwise battery still drained
>    * Put everything batteries, cars and mats in their designated places before leaving the arena.

3. How to get GUI for the Jetson when running the car?
> * VNC (is installed on the Vicon server and can be used to see the Jetson GUI) 
> *  Using ssh and X port forwarding 
  ```
    # For Example
    ssh -X orin@192.168.1.#
  ```
> * Launch station on PC for visualization.(Needs docker if you're not using Ubuntu 22) 

4. What are the packages I need to install in my ros workspace?  
```
f1tenth_ws/
├── build/                          # Build artifacts (auto-generated)
│
├── install/                        # Installed packages (auto-generated)
│
├── log/                            # Build and runtime logs (auto-generated)
│
└── src/                            # Source packages
    ├── f1tenth_control/            # Main package with launch files and Control code
    │
    ├── f1tenth_system/             # F1tenth system packages
    │
    ├── motion_capture_tracking/    # get pose and odometry data
    │
    ├── f1tenth_simulator/          # (Only on PC)F1tenth simulator with lidar
        
```
5. How to Launch Sensors?
```
# Starts all sensors without rviz visualization
ros2 launch f1tenth_control sensors_launch.py
# or
ros2 launch f1tenth_control sensors_launch.py start_cam:=true start_lidar:=true
# You can get visualization by running
ros2 launch f1tenth_control sensors_launch.py start_visualization:=true

```
6. How to launch teleop or drive by wire?
```
ros2 launch f1tenth_stack bringup_launch.py 
# or
ros2 launch f1tenth_stack no_lidar_bringup_launch.py 
```



    

## Background

    • Shut down computer internally before unplugging
    • Put away Mats
    • Never change bashrc file
    • Joystick always in X mode, if mode is switched by accident, it takes some time for it to go back (need to rerun teleop)
    • Labels dont matter (except joystick)
    • avoid software upgrades
    • don’t lose the dummy hdmi, always plug it in before using VNC
    • Don’t use “python” use “python3”
    • May need to put ‘#path to python install’  in top of scripts
    • Lidar will not work unless powered by jetson battery (not wall)
    • Hot glue the vicon markers if they fall off
    • Make sure connected to viconrouter wifi

## Motion Capture System

    • Vicon host ip is (currently) ‘192.168.1.2’ change in motion_capture_tracking

    • Shutdown VICON completely when done, (go offline in tracker)

    • If markers are not visible, click `Track`

    • If car needs to be re-added to be vicon tracker, face car to window origin is marked with black tape.