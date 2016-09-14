# Tele op

To control the youBot with a keyboard:

1. First start the ROS master (in our case on the youBot)

`roscore`

2. start the youbot driver ROS interface (in our case on the youBot):

`rosrun youbot_driver_ros_interface youbot_driver_ros_interface`

3. start the youbot keyboard teleop programm (on youBot or remotely connected laptop):

`rosrun youbot_driver_ros_interface youbot_keyboard_teleop.py`