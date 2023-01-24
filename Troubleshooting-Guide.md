
# 1. The changes I made on a file are not taking effect on the package configuration/robot's behavior.
- You need to build your workspace every time you modify a file:

    ```
    cd <ros2_ws>
    colcon build
    #continue what you're doing...
    ```

# 2. [`slam_toolbox]: Message Filter dropping message: frame 'laser'`
- Try to up `transform_timeout` by 0.1 in linorobot2_navigation/config/slam.yaml until the warning is gone.


# 3. `target_frame - frame does not exist`
- Check your <robot_type>.properties.urdf.xacro and ensure that there's no syntax errors or repeated decimal points.

# 4. Weird microROS agent behavior after updating the Linux/ROS
- Don't forget to update the microROS agent as well after your updates. Just run:
    
    ```
    bash update_microros.bash
    ```
# 4. The Polybot robot does not respond to any commands.
- Make sure that the microcontroller error LED is not blinking. Replug the USB that connects the microcontroller to the robot computer.

# 5. I cant see any of the topics that the robot computer should be publishing to.
- Make sure that the microcontroller error LED is not blinking. Replug the USB that connects the microcontroller to the robot computer.
- Otherwise, this usually happens if you are to fast at either running the SLAM or Navigation launch files before the ROS2 agent has properly started and connected to the microcontroller. A full reboot of the robot computer is necessary for fixing this problem.   