# Safety Training

1. Safety mats need to be put away while using the cars in the Robotics arena
2. Put in Jetson battery.(Jetson requires at least 12V supply and the battery life is approximately 30mins)
3. VNC (is installed on the Vicon server and can be used to see the Jetson GUI)
4. f1tenth_ws directory structure
```
f1tenth_ws/
├── build/                          # Build artifacts (auto-generated)
│
├── docs/                           # Documentation
│
├── install/                        # Installed packages (auto-generated)
│
├── log/                            # Build and runtime logs (auto-generated)
│
└── src/                            # Source packages
    ├── f1tenth_control/            # F1/10 control packages
    │
    ├── f1tenth_system/             # F1/10 system packages
    │
    ├── motion_capture_tracking/    # get pose and odometry data
    │
    ├── f1tenth_simulator/          # GEM vehicle simulator
    │
    └── reference_motion_capture_system/  # Reference implementation (not a dependency)
```
5. Launch Sensors
```
# Starts all sensors without rviz visualization
ros2 launch f1tenth_control sensors_launch.py
# or
ros2 launch f1tenth_control sensors_launch.py start_cam:=true start_lidar:=true
# You can get visualization by running
ros2 launch f1tenth_control sensors_launch.py start_visualization:=true

```
6. Put in main motor battery and lock in place using the pin.
7. Launch teleop
```
ros2 launch f1tenth_stack bringup_launch.py 
# or
ros2 launch f1tenth_stack no_lidar_bringup_launch.py 
```
8. A Joystick is assigned to each car. 
9. When not actively running the car in the arena plug into monitor and use power from wall.
10. Put everything away (batteries, mats)

## Batteries:

    * Always charge jetson batteries immediately after use, they take a long time
    * Label on top for jetson battery (12v) Must Hear a click or battery could fly out
    * LIPOs must be attended at all times and put in bag when not in car
    * Charge LIPOs on store mode if not in use for more than 3 days
    * Jetsons cant be charged overnight anymore, put away in fireproof bag when done with session
    * Performance sometimes degrades as Jetson battery depletes
    * Disconnect Jetson from battery mount otherwise battery still drained
    

## Other:

    • Shut down computer internally before unplugging
    • Put away Mats
    • Remind students to never change bashrc file
    • Use ssh and xforwarding DONT USE VNC
```
#Example
ssh -X orin@192.168.1.#
```
    • Joystick always in X mode, if mode is switched by accident, it takes some time for it to go back (need to rerun teleop)
    • Labels dont matter (except joystick)
    • never do software upgrade or joystick will break (sudo upgrade)
    • don’t lose the dummy hdmi, always plug it in before using VNC
    • Don’t use “python” use “python3”
    • May need to put ‘#path to python install’  in top of scripts
    • Lidar will not work unless powered by jetson battery (not wall)
    • Hot glue the vicon markers if they fall off
    • Make sure connected to viconrouter wifi
    • Power mode to desktop (car1, car2), max on car 3



## Vicon:

    • Vicon host ip is (currently) ‘192.168.1.2’ change in motion_capture_tracking

    • Shutdown VICON completely when done, (go offline in tracker)

    • If balls not showing, click `Track`

    • If car needs to be re-added to be vicon tracker, face car to window origin is marked with black tape.