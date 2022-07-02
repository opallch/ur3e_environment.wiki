11. To connect to the UR you have to be on the same network as the one of the lab (CL-Lab). Then run the launch file that starts the robot driver and the controllers:
```
ros2 launch ur_bringup ur_control.launch.py ur_type:=ur3e robot_ip:=192.168.0.4 launch_rviz:=true reverse_ip:=[your ip address. Find it with 'ifconfig'] limited:=true
```
12. Send some goal to the Joint Trajectory Controller by using a demo node from ros2_control_demos package by starting the following command in another terminal:
```
ros2 launch ur_bringup test_joint_trajectory_controller.launch.py
```
13. To test the driver with the example MoveIt-setup, first start the controllers with the command at [11] then start MoveIt.
```
# Open a new terminal and see running containers
docker ps
# Identify the container ID of ros2_webots, and connect to it
docker exec -it [container id] bash
ros2 launch ur_bringup ur_moveit.launch.py ur_type:=ur3e robot_ip:=192.168.0.4 launch_rviz:=true reverse_ip:=[your ip address. Find it with 'ifconfig']
```