# Polybot info
The Polybot robots are a set of 8 small differential drived robots developed for AAU SmartLab by Polybots.

The Polybot robots use a custom configured linorobot package and firmware that can be found here:
* [linorobot ROS2 package](https://github.com/AAUSmartProductionLab/linorobot2)
* [Linorobot firmware](https://github.com/AAUSmartProductionLab/linorobot2_hardware)

All Polybot robots consist of a robot computer (Raspberry pi 4 model B) that runs Ubuntu 22.04 and the ROS2 version Humble Hawksbill and all necessary software and hardware should already be installed on them. 

# Booting the Polybot robot.
Connect the yellow XT60 on the Polybot robot to a battery with a voltage that ranges between 11.1-12 V (preferably not above 12 V)
The Robot computer will then automatically boot up.
 
The robot computer of each Polybot robot is set up to automatically connect to a WIFI with SSID = PolyBotNet
When the Polybot robots are connected to the network, they can be accessed using SSH (make sure that your PC also is set up to allow SSH connections).
Each Polybot robot have a unique hostname that can be used for connecting with SSH, the hostname is physically marked on the individual robots.

``` console
ssh ubuntu@polybot[ID].local
```  
Replace [ID] with the ID specified on the individual Polybot robots.

Hereafter it should then be possible do a normal run as described [here](https://github.com/AAUSmartProductionLab/linorobot2/wiki/Normal-run)

# Polybot troubleshooting
## The Polybot robot does not respond to any commands.


 # Useful programs
[Angry Ip Scanner](https://angryip.org/) Is a useful program that can be used to discover the IP address of the Polybot robots.
It is supported by both Windows and Linux.

[Terminator](https://www.geeksforgeeks.org/terminator-a-linux-terminal-emulator/) Terminator is Linux terminal emulator that can easily split a terminal into multiple windows and support group typing for easy multi SSH into same device.