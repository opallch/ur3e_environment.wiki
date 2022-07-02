1. Make sure you have done step 1-5 [here](https://github.com/opallch/ur3e_environment/wiki/Getting-Started-with-the-Real-UR).

### in Docker on Ubuntu and MacOS
2. on another terminal, run:
```
docker exec -it <container-id> bash
```
- If you don't know how to get the container id or want to know more about `docker exec`, please check out [Docker Tips](https://github.com/opallch/ur3e_environment/wiki/Docker-Tips).

3. send some goal to the Joint Trajectory Controller by using a demo node from `ros2_control_demos` package by starting the following command in the terminal in step 2:
```
ros2 launch ur_bringup test_joint_trajectory_controller.launch.py
```

### on WSL
2. On another terminal, send some goal to the Joint Trajectory Controller by using a demo node from `ros2_control_demos` package by starting the following command in another terminal:
```
ros2 launch ur_bringup test_joint_trajectory_controller.launch.py
```