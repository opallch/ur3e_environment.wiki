**NOTE:** This page shows you how to manipulate the real UR. If you do not have the access to the real UR at the moment, you may also work only with the rviz simluation by using the [Fake Hardware Option](https://github.com/opallch/ur3e_environment/wiki/Fake-Hardware).

1. Make sure you have started the X-Server. If not:
* For Ubuntu: `xhost +local:*` or `xhost +local:docker` (for docker) on Terminal
* For Mac: e.g. [XQuartz](https://www.xquartz.org/). To install and configure it, follow this [tutorial](https://affolter.net/running-a-docker-container-with-gui-on-mac-os/)
* For WSL: e.g. [VcXsrvs](https://sourceforge.net/projects/vcxsrv/). To configure it, follow this [tutorial](https://techcommunity.microsoft.com/t5/windows-dev-appconsult/running-wsl-gui-apps-on-windows-10/ba-p/1493242). 

2. Make sure your laptop is connected in the same network as the one of the lab (CL-Lab). 

3. [Only for Ubuntu & MacOS] Start the container if you haven't: 
```
docker start -i <container-id>
```
- If you don't know how to get the container id, please check out [Docker Tips](https://github.com/opallch/ur3e_environment/wiki/Docker-Tips).

4. Make sure you have replaced `{{SERVER_IP_REPLACE}}` of the file `cocobot_ws/src/Universal_Robots_ROS2_Driver/ur_robot_driver/resources/ros_control.urscript` with `"<your host IP>"`.
- If you don't know your IP-address, you can check it with:
```
ifconfig
```

5. Run the launch file that starts the robot driver and the controllers (on WSL or in Docker for Ubuntu & MacOS):
```
ros2 launch ur_bringup ur_control.launch.py ur_type:=ur3e robot_ip:=192.168.0.4 launch_rviz:=true reverse_ip:=<your IP address> limited:=true
```

6. On the UR, run the external control program. 

7. Now you can manipulate the UR [with](https://github.com/opallch/ur3e_environment/wiki/with-MoveIt) or [without](https://github.com/opallch/ur3e_environment/wiki/without-MoveIt) MoveIt.