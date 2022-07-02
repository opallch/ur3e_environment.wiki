## I. ROS2 Foxy - Webots on Ubuntu or Mac (with or without GPU)

A ROS2 Foxy (docker) setup with all the required dependencies for this project (and it will be updated on the go), coupled with Webots simulator R2022a in a Ubuntu 20.04 environment. The setup may work with or without GPU (follow the corresponding guidelines). 

### Prerequisites

These tools will be installed in step 3. Ignore it if they are already installed 

* [docker](https://docs.docker.com/engine/install/ubuntu/) (and make sure is running)
* [docker-compose](https://docs.docker.com/compose/install/)
* [docker-nvidia2](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)
* Xserver
    * For Ubuntu: `xhost +local:*` or `xhost +local:docker (for docker)` on Terminal
    * For Mac: e.g. [XQuartz](https://www.xquartz.org/). To install and configure it, follow this [tutorial](https://affolter.net/running-a-docker-container-with-gui-on-mac-os/)
  
### Installation
To be clear, [LOCAL] indicates the steps need to be run on your local machine, [DOCKER] in the docker you will build, and [UR] on the ur3e robot.

1. [LOCAL] Open a terminal, navigate in the 'home' directory, and create a folder in which you will save the dockerfiles, eg "ur3e_utilities".
```
mkdir -p ur3e_utilities
chown -R $USER:$USER /home/$USER/ur3e_utilities
cd ur3e_utilities
```
2. [LOCAL] Git clone [this repository](https://github.com/ccbts/084_ccbts_utils) in the root of your workspace folder (ur3e_utilities):
```
git clone https://github.com/ccbts/084_ccbts_utils.git
```
3. [LOCAL] Install the dependencies (skip this step if the dependencies were already installed)
* For Ubuntu with GPU:
  ```
  chmod +x ./084_ccbts_utils/webots_ros2/setup_project_ubuntu_gpu.sh;
  sudo bash ./084_ccbts_utils/webots_ros2/setup_project_ubuntu_gpu.sh
  ```
* For Ubuntu without GPU:
  ```
  chmod +x ./084_ccbts_utils/webots_ros2/setup_project_ubuntu_nogpu.sh
  sudo bash ./084_ccbts_utils/webots_ros2/setup_project_ubuntu_nogpu.sh
  ```
* For Mac:
  ```
  chmod +x ./084_ccbts_utils/webots_ros2/setup_project_mac.sh;
  /bin/bash ./084_ccbts_utils/webots_ros2/setup_project_mac.sh
  ```
4. [LOCAL] Add the user to the sudo group:
```
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
```
5. [LOCAL] Build the docker:
* With GPU:
  ```
  docker-compose -f 084_ccbts_utils/webots_ros2/compose-ubuntu.yaml build
  ```
* Without GPU:
  ```
  docker-compose -f 084_ccbts_utils/webots_ros2/compose-ubuntu-nogpu.yaml build
  ```
6. Run the docker (May need `sudo`). Remember you may need to run **xhost +local:docker** every time you run this command:
* If there is GPU on the system:
  ```
  docker run --gpus=all -it -e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix:rw -p 50001-50003:50001-50003 ros2_webots
  ```
* Otherwise:
  ```
  docker run --rm -it --user=root -e DISPLAY -e TERM   -e QT_X11_NO_MITSHM=1  -v /tmp/.X11-unix:/tmp/.X11-unix   -v /etc/localtime:/etc/localtime:ro  -p 50001-50003:50001-50003 ros2_webots
  ```
7. By now, you already set up and can interact with ROS2 and Webots in docker. Inside the docker, install the rest repositories. Remember to source everytime you open a new terminal:
```
cd cocobots_ws/src/;
git clone https://github.com/opallch/ur3e_environment.git
cd ..;
colcon build;
source install/local_setup.bash;
export PYTHONPATH=${PYTHONPATH}:/home/${USER}/cocobots_ws/install/ur3e_environment/lib/python3.8/site-packages
```
8. To launch the simulation, run this command, otherwise, to control the UR from ROS2, move to step 8 to install the drivers:
```
ros2 launch ur3e_environment ur3e_launch.py
```
9. To manipulate the Universal Robot arm, install the UR driver. In the cocobots_ws directory run:
```
git clone -b foxy https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver.git src/Universal_Robots_ROS2_Driver
vcs import src --skip-existing --input src/Universal_Robots_ROS2_Driver/Universal_Robots_ROS2_Driver.repos
rosdep update
rosdep install --ignore-src --from-paths src -y -r
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
```
10. Install the moveit package and dependencies. In the cocobots_ws directory run:
```
sudo apt-get install ros-foxy-moveit ros-foxy-warehouse-ros-mongo
``` 
<!-- 10. Create the connection between the PC and the robot. Connect the PC with the ethernet cable of the UR. Then open Network Settings and create a new Wired (Ethernet) connection with these settings. You may want to name this new connection UR or something similar:
```
IPv4
Manual
Address: 192.168.1.101
Netmask: 255.255.255.0
Gateway: 192.168.1.1
``` -->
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
14. (optional) create a new image (with all moveit pkgs installed)
```
# Open a new terminal and see running containers
docker ps
# Identify the container ID of ros2_webots, and save its state
docker commit [container id] [container new name, eg ros2_webots_ur]
```


### Tips
* To be able to edit code from within the container, run the container from a terminal:
```
docker run --gpus=all -it -e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix:rw ros2_webots
```
Open VSCode, download the 'Remote - Containers' extension, click on the green bottom-left button, select 'Attach to running container' and choose the running container