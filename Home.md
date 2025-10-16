# Introduction
The F1tenth platform is based on the [Roboracer Project](https://f1tenth.readthedocs.io/en/foxy_test/getting_started/intro.html). This wiki will help you get started with using the system.

This wiki will cover the following:
1. [System Overview](https://github.com/UIUC-Robotics/f1tenth_ws/wiki/Home/_edit#system-overview)
2. [Background and Safety](https://github.com/UIUC-Robotics/f1tenth_ws/wiki/Background-and-Safety)
2. [Getting Started](https://github.com/UIUC-Robotics/f1tenth_ws/wiki/Getting-Started)
3. [F1tenth Simulator](https://github.com/UIUC-Robotics/f1tenth_ws/wiki/F1tenth-Simulator)

# System Overview
The image below represents the flow of information on the F1tenth Autonomous Vehicle System.
<img src="https://f1tenth.readthedocs.io/en/foxy_test/_images/f1tenth_sys_flow_NEW.png"
     alt="System overview"
     style="display:block; margin:0 auto; width:50%; height:auto;">

The NVIDIA Orin Nano is the main brain of the entire system. It gives commands to the VESC which controls the Servo and the Brushless Motor on the F1tenth Vehicle. The NVIDIA Orin Nano also receives information from the LiDAR via Ethernet. All of these communication are done through ROS 2, we’ll go over how to set that up later on.

The Pit/Host laptop is is your main computer that’s used as remote access to the onboard computer of the car. The operating system on this laptop doesn’t matter since we’re only using it for remote access via SSH or remote desktop. We’ll discuss how to use the simulator in a later section.

# Hardware Overview

<img src="https://publish.illinois.edu/robotics-autonomy-resources/files/2023/11/F1TENTH-1536x870.png"
     alt="System hardware"
     style="display:block; margin:0 auto; width:50%; height:auto;">