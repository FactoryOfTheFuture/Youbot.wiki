# Startup the youBot:

1. Connect the battery or wall charger to the youBot.

2. Press the on/off button untill the youBot starts.

3. Press the on/off button for approx 2 sec untill the message pc is on appears, then release the button.

4. Press the on/off button for approx 5 sec untill the message motors is on appears, then release the button.

# Tele op

To control the youBot with a keyboard:

1. Start the ROS master (in our case on the youBot)

`roscore`

2. Start the youbot driver ROS interface (in our case on the youBot):

`rosrun youbot_driver_ros_interface youbot_driver_ros_interface`
`# replace rosrun with roslaunch`

3. Start the youbot keyboard teleop programm (on youBot or remotely connected laptop):

`rosrun youbot_driver_ros_interface youbot_keyboard_teleop.py`