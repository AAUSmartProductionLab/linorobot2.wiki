
    cd <host_machine_ws>/src/linorobot2
    . install/setup.bash

If you need to build, then use the following command:

    colcon build

Remember! it is only necessary to build inside the linorobot2 repo and not outside in the root of the workspace folder, as this will build all packages, including rplidar and microros, which we do not need or want to do.
    
### For running robot with remote rviz, joystick control.
    ros2 launch linorobot2_bringup bringup_multi.launch.py joy:=true
This will also start the ROS2 agent that communicates with the microcontroller. If this is the first run after a reboot, the microcontroller will have to be disconnected and then reconnected to the robot computer in order for it to properly connect to the ROS2 agent script. This is also indicated on the microcontroller itself as an error LED will begin to blink.

Then if you wish to run SLAM (Remember to first run this when the ROS2 agent is up and running):

    ros2 launch linorobot2_navigation slam.launch.py

If you wish to navigate later on, then run the following command in a new terminal (still keep the others open):

    ros2 launch nav2_bringup navigation_launch.py




    
