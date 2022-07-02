* To launch the simulation, run this command, otherwise, to control the UR from ROS2, move to step 8 to install the drivers:
```
ros2 launch ur3e_environment ur3e_launch.py
```

* You have to modify the ur3e_environment/ur3e_driver.py to control the UR3e as you want to. An example can be found [here](https://github.com/cyberbotics/webots_ros2/wiki/Example-Universal-Robots) with this [controller](https://github.com/cyberbotics/webots_ros2/blob/master/webots_ros2_universal_robot/webots_ros2_universal_robot/ur5e_controller.py)