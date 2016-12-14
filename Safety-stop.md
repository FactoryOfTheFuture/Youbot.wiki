To ensure the safety of the robot, an emergency stop is placed on top of the robot. This emergency stop is connected to the robotic arm and motor controllers of the robot (the moving parts).

The robot has two possible safety stops. A hard stop and a soft stop. The hard stop shuts off the 24Volt of the whole robot. The motors and arm are powered by this supply and will be shut down. 

The soft stop is embedded in the motor controller and arm. When this stop is enabled the motor controllers and arm will go to a safe state, but will still be powered by the 24 Volts. All the other electronics that are powered by this 24 volts will still receive the 24 Vols and continue to work normally.  

With an eye on the possibility of a jetson or other embedded computer, there is chosen to use the soft stop as emergency stop. A hard stop will shut down the embedded computer and can cause possible problems to the software of the computer. 

Information about the connection of the safe stop can be found with the following link:
http://www.youbot-store.com/wiki/index.php/Soft_Stop  


Below is a figure how the emergency stop with normally closed breakers is connected to the safe stop connection on the arm and the motor controller. The line collers represents the coller of the cables. 
![emergency stop circuit](https://github.com/FactoryOfTheFuture/Technical_drawings/blob/master/emergency%20electric%20circuit.jpg)