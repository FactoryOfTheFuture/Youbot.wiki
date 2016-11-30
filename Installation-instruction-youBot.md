This installation instruction only applies for the youBot.

1. install ubuntu 14.04 LTS on the youBot via USB (e.g. UNetbootin)
[Download Ubuntu](http://releases.ubuntu.com/14.04/) 
[Download UNetbootin](https://sourceforge.net/projects/unetbootin/)

2. install ROS indigo full desktop   
[Installation instructions](http://wiki.ros.org/indigo/Installation/Ubuntu)

3. create ROS catkin workspace   
[Instructions](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)

4. install youbot drivers   
[Installation instruction](http://www.youbot-store.com/wiki/index.php/Youbot_driver#Ubuntu_with_ROS_Indigo)

5. install youbot ROS package 
[Installation instruction](http://www.youbot-store.com/wiki/index.php/ROS_Wrapper#ROS_Indigo)

6. clone this github:  
`git clone --recursive https://github.com/FactoryOfTheFuture/youBot.git`

7. make the workspace:  
`$ catkin_make`

8. install ros packages  
`$ sudo apt-get install ros-indigo-hokuyo-node`  
`$ sudo apt-get install ros-indigo-gmapping`  
`$ sudo apt-get install ros-indigo-teleop-twist-joy`  
`$ sudo apt-get install ros-indigo-joy`    
`$ sudo apt-get install ros-indigo-map-server`  
`$ sudo apt-get install ros-indigo-dynamixel-motor`  
`$ sudo pip install ds4drv`



9. to install laser scanners follow this [Link](http://wiki.ros.org/hokuyo_node/Tutorials/UsingTheHokuyoNode)

10. to install the slaw simple IK follow this [Link](https://github.com/smARTLab-liv/slaw_youbot_arm_navigation)

11. to install youbot battery monitor follow this [Link](https://github.com/mas-group/youbot_diagnostics/tree/indigo-devel/youbot_battery_monitor)

12. add user to dialout group  
`$ sudo adduser <the user you want to add> dialout`  
`$ sudo reboot`

13. install ps3 controller follow this [Link](http://wiki.ros.org/ps3joy?distro=indigo)

14. copy from bringup package the rc.local file to /etc/rc.local

15. copy udev rules

## Install find object 2d

1. install libopencv Non free

`$ sudo add-apt-repository --yes ppa:xqms/opencv-nonfree`  
`$ sudo apt-get update`    
`$ sudo apt-get install libopencv-nonfree-dev`    

2. clone repository

`# Install ROS Groovy/Hydro/Indigo/Jade (catkin build):`    
`$ cd ~/catkin_ws`  
`$ git clone https://github.com/introlab/find-object.git src/find_object_2d`    
`$ catkin_make`

***

# Troubleshooting

**error: **  
`[youbot_driver-1] process has died [pid 5173, exit code 127, cmd /opt/ros/indigo/lib/youbot_driver_ros_interface/youbot_driver_ros_interface base/joint_states:=/joint_states arm_1/joint_states:=/joint_states __name:=youbot_driver __log:=/home/youbot/.ros/log/fb885590-96b7-11e6-9a8d-000cf65bbacf/youbot_driver-1.log].
log file: /home/youbot/.ros/log/fb885590-96b7-11e6-9a8d-000cf65bbacf/youbot_driver-1*.log
`  
**fix:**  
1. check if emergency stop is pressed.    
2. run this command:    
`$ sudo ldconfig /opt/ros/indigo/lib`

**error with smach viewer in ros indigo**  
`Exception in thread Thread-6:
Traceback (most recent call last):
  File "/usr/lib/python2.7/threading.py", line 810, in __bootstrap_inner
    self.run()
`  

Solution: [Link](http://answers.ros.org/question/186955/smach_viewer-does-not-work-in-indigo/)