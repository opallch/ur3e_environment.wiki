**Note**: The Python MoveIt2 interface is under development. The current option to manipulate the UR with MoveIt is using Rviz2 plug-in and/or using the C++ Interface. The official tutorial can be found [here](https://moveit.picknik.ai/foxy/index.html).

1. Make sure you have done step 1-5 [here](https://github.com/opallch/ur3e_environment/wiki/Getting-Started-with-the-Real-UR).

### in Docker on Ubuntu and MacOS
2. on another terminal, run:
```
docker exec -it <container-id> bash
```
- If you don't know how to get the container id or want to know more about `docker exec`, please check out [Docker Tips](https://github.com/opallch/ur3e_environment/wiki/Docker-Tips).

3. start MoveIt on the terminal in step 2:
```
ros2 launch ur_bringup ur_moveit.launch.py ur_type:=ur3e robot_ip:=192.168.0.4 launch_rviz:=true reverse_ip:=<your IP address>
```

### on WSL
2. start MoveIt on another terminal:
```
ros2 launch ur_bringup ur_moveit.launch.py ur_type:=ur3e robot_ip:=192.168.0.4 launch_rviz:=true reverse_ip:=<your IP address>
```