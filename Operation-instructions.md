# Startup the youBot:

1. Connect the battery and/or wall charger to the youBot and set the YouBot in [embryo position](http://www.youbot-store.com/wiki/index.php/Move_the_arm_in_startup_(embryo)_position)

2. Press the on/off button untill the youBot starts.

3. Press the on/off button for approx 2 sec untill the message pc is on appears, then release the button.

4. Press the on/off button for approx 5 sec untill the message motors is on appears, then release the button.

5. Press the on/off button on the robot arm (red = off, green = on).

6. Connect to Youbot.

7. Start the bringup launch file when PC is boot up.

***
# Connect to Youbot

There are two options to connect, via SSH or Remote Desktop.  
For windows is [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) preferred, in Linux or MacOS SSH is build in to the terminal.

1. login SSH
`ssh youbot@[youbot ip adress] (e.g. $ ssh youbot@172.16.0.2)` 

2. enter password and press enter.

For Remote Desktop the Remina Remote Desktop client is preferred (Linux Ubuntu)

1. make vnc profile with same ip and login as with SSH.

***
# Bringup launchfile 

With the following command the robot can be started up:

`$ roslaunch youbot_bringup bringup.launch`

There are serveral argument which can be added to this command e.g.

`$ roslaunch youbot_bringup bringup.launch sim:=true`

The following options are available at this moment:

`````
<!-- define argument, use example: roslaunch .... bringup.launch sim:=true -->
	<arg name="sim" default="true"/>
	<arg name="arm" default="true"/>
	<arg name="laser" default="false"/>
	
	<!-- teleop -->
	<arg name="teleop" default="true"/>
	<arg name="keyboard" default="true"/>
	<arg name="ps3" default="false"/>
	<arg name="arm_teleop" default="false"/>

	<!-- visual = start rviz -->
	<arg name="visual" default="true"/>
	<arg name="rvizconfig" default="$(find youbot_bringup)/rviz/urdf.rviz" />
`````


***

# Driving tele op

To control the youBot with a keyboard:

1. Start the ROS master (in our case on the youBot)  
`$ roscore`

2. Start the youbot driver ROS interface (in our case on the youBot):  
`$ roslaunch youbot_driver_ros_interface youbot_driver.launch`

3. Start the youbot keyboard teleop programm (on youBot or remotely connected laptop):  
`$ rosrun youbot_driver_ros_interface youbot_keyboard_teleop.py`

## Arm tele op

To startup the arm the following sequence must be done:

1. enable the power on the motors (see start up youbot)
2. start roscore is it doesnt't run already  
`$ roscore`

3. Start the youbot driver ros interface if it doesn't run already  
`$ roslaunch youbot_driver_ros_interface youbot_driver.launch`  
(If there's an error about slaves that are not connected it probably means that the arm is not ON)
  
4. Start youbot arm interface  
`$ rosrun youbot_driver_ros_interface youbot_arm_test`

### Inverse Arm Kinematics

To startup the arm the following sequence must be done:

1. enable the power on the motors (see start up youbot)
2. start roscore is it doesnt't run already  
`$ roscore`
3. Start the youbot driver ros interface if it doesn't run already  
`$ roslaunch youbot_driver_ros_interface youbot_driver.launch`  
(If there's an error about slaves that are not connected it probably means that the arm is not ON)  

4. Start the youbot inverse arm kinematics:    
`$ roslaunch slaw_youbot_arm_navigation_utils slaw_arm_navigation.launch`  

5. Tuck and untuck the arm with the following comments:  
`$ rosservice call /untuck_arm`  
`$ rosservice call /tuck_arm`  

6. Set waypoints for the arm with the following comment:  
`$ rosservice call /move_arm_ik tabtab`  
(the position of the gripper point can be typed in with x,y,z coordinates. left or right needs to be typed in by 'side:'. velocity control can be set to 'true' to control the velocity instead of as fast as possible)


***

# Making a Map

1. run bringup file with parameters:  
`$ roslaunch youbot_bringup bringup.launch mapping:=true youbot:=true`

2. drive robot with teleop or ps4 controller (visualize map on remote laptop with Rviz)

3. when finished, save the map  [Info](http://wiki.ros.org/map_server):   
`$ roscd youbot_bringup`   
`$ cd maps`  
`$ rosrun map_server map_saver -f map`  