# Introduction

The F1tenth platform is based on the [Roboracer Project](https://f1tenth.readthedocs.io/en/foxy_test/getting_started/intro.html). This wiki will help you get started with using the system.

This wiki will cover the following:

1. [System Overview](https://github.com/UIUC-Robotics/f1tenth_ws/wiki/Home/_edit#system-overview)
2. [Background and Safety](https://github.com/UIUC-Robotics/f1tenth_ws/wiki/Background-and-Safety)
3. [Software Setup](https://github.com/UIUC-Robotics/f1tenth_ws/blob/main/src/docs/Software-Setup.md)
4. [Getting Started](https://github.com/UIUC-Robotics/f1tenth_ws/blob/main/src/docs/Getting-Started.md)
5. [F1tenth Simulator](https://github.com/UIUC-Robotics/f1tenth_simulator?tab=readme-ov-file#f1tenth-simulator)

# System Overview

The image below represents the flow of information on the F1tenth Autonomous Vehicle System.

<img src="images/f1tenth_system-1536x864.png" alt="System overview"      style="display:block; margin:0 auto; width:60%; height:auto;">

The NVIDIA Orin Nano is the main brain of the entire system. It gives commands to the VESC which controls the Servo and the Brushless Motor on the F1tenth Vehicle. The NVIDIA Orin Nano also receives information from the LiDAR via Ethernet. All of these communication are done through ROS 2, we’ll go over how to set that up later on.

The Pit/Host laptop is is your main computer that’s used as remote access to the onboard computer of the car. The operating system on this laptop doesn’t matter since we’re only using it for remote access via SSH or remote desktop. We’ll discuss how to use the simulator in a later section.

# Hardware Overview

<img src="images/F1TENTH-1536x870.png" alt="Hardware overview" style="display:block; margin:0 auto; width:60%; height:auto;">

