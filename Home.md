# linorobot2 intro
![linorobot2](https://github.com/AAUSmartProductionLab/linorobot2/blob/galactic/docs/linorobot2.gif)
linorobot2 is a ROS2 port of the [linorobot](https://github.com/linorobot/linorobot) package. If you're planning to build your own custom ROS2 robot (2WD, 4WD, Mecanum Drive) using accessible parts, then this package is for you. This repository contains launch files to easily integrate your DIY robot with Nav2 and a simulation pipeline to run and verify your experiments on a virtual robot in Gazebo. 

Once the robot's URDF has been configured in linorobot2_description package, users can easily switch between booting up the physical robot and spawning the virtual robot in Gazebo. 

![linorobot2_architecture](https://github.com/AAUSmartProductionLab/linorobot2/blob/galactic/docs/linorobot2_launchfiles.png)

Assuming you're using one of the tested sensors, linorobot2 automatically launches the necessary hardware drivers, with the topics being conveniently matched with the topics available in Gazebo. This allows users to define parameters for high level applications (ie. Nav2 SlamToolbox, AMCL) that are common to both virtual and physical robots.

The image below summarizes the topics available after running **bringup.launch.py**.
![linorobot2_hardware](https://github.com/AAUSmartProductionLab/linorobot2/blob/galactic/docs/microcontroller_architecture.png)

The microcontroller itself can not directly communicate with the ROS2 network, as the DDS protocol is not optimized for resource limited devices. Therefore the communication between the microcontroller and robot computer is handled through an agent script that acts as a middle man between the ROS2 network and the resource limited micro controller.

It is therefore necessary to have the ROS2 agent running on the computer that is somehow connected to the microcontroller (Serial or WIFI). This computer must also be connected to the ROS2 network.

An in-depth tutorial on how to build the robot is available in [linorobot2_hardware](https://github.com/linorobot/linorobot2_hardware).
