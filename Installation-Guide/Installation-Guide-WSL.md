## II. ROS2 Foxy - Webots on WSL (with or without GPU)

A ROS2 Foxy setup with all the required dependencies for this project (and it will be updated on the go), coupled with Webots simulator R2022a in a WSL environment. 
The setup may work with or without GPU (follow the corresponding guidelines). 

<!-- <details>
  <summary>Click to expand!</summary>
  
## II. ROS2 + Webots on NVidia docker -->

### Prerequisites

<!-- * [docker](https://docs.docker.com/engine/install/ubuntu/) (and make sure is running)
* [docker-compose](https://docs.docker.com/compose/install/)
* For WSL: [docker-nvidia2](https://docs.nvidia.com/cuda/wsl-user-guide/index.html) -->
The nvidia-docker2 for WSL currently does not support OpenGL applications like Webots, thus, it cannot be installed through a docker. For that reason, that bash script of step 3 will be used instead, or ignore that step if already these tools are installed:

* [ROS2 Foxy](https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html)
* [Webots](https://cyberbotics.com/doc/guide/installation-procedure#installing-the-debian-package-with-the-advanced-packaging-tool-apt)
* Xserver running, eg [VcXsrvs](https://sourceforge.net/projects/vcxsrv/). To configure it, follow this [tutorial](https://techcommunity.microsoft.com/t5/windows-dev-appconsult/running-wsl-gui-apps-on-windows-10/ba-p/1493242). 


### Installation

1. Open a terminal, navigate in the 'home' directory, and create a folder "cocobots_ws". This will be your workspace directory

```
mkdir -p cocobots_ws/src
chown -R $USER:$USER /home/$USER/cocobots_ws
cd cocobots_ws 
```
2. Git clone [this repository](https://github.com/ccbts/084_ccbts_utils) in the root of your workspace folder (cocobots_ws):
```
git clone https://github.com/ccbts/084_ccbts_utils.git
```
3. Install the dependencies
```
chmod +x ./084_ccbts_utils/webots_ros2/setup_project_wsl.sh;
sudo bash ./084_ccbts_utils/webots_ros2/setup_project_wsl.sh
```
4. Create the workspace
```
colcon build
```
5. Source the workspace (and do it every time you open a new terminal):
```
source install/setup.bash
```
6. By now, you already set up and can interact with ROS2 and Webots in docker. Inside the docker, install the rest repositories. Remember to source everytime you open a new terminal.
```
cd src/;
git clone https://github.com/opallch/ur3e_environment.git
cd ..;
colcon build;
source install/local_setup.bash;
export PYTHONPATH=${PYTHONPATH}:/home/${USER}/cocobots_ws/install/ur3e_environment/lib/python3.8/site-packages
```
7. Configure the Xserver following this [tutorial](https://techcommunity.microsoft.com/t5/windows-dev-appconsult/running-wsl-gui-apps-on-windows-10/ba-p/1493242) (First option: VcXsrv Windows X Server). To avoid having to export the DISPLAY every time that WSL is launched, you can include the command at the end of the /etc/bash.bashrc file:
```
echo "export DISPLAY="`grep nameserver /etc/resolv.conf | sed 's/nameserver //'`:0" >> /home/$USER/.bashrc
```
If webots still don't open even after the installation, then run 
```
echo "export DISPLAY=$(grep nameserver /etc/resolv.conf | awk '{print $2}'):0.0" >> /home/$USER/.bashrc
```
9. To launch the simulation, run this command, otherwise, to control the UR from ROS2, move to step 10 to install the drivers:
```
ros2 launch ur3e_environment ur3e_launch.py
```
10. To manipulate the Universal Robot arm, install the UR driver. In the cocobots_ws directory run:
```
git clone -b foxy https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver.git src/Universal_Robots_ROS2_Driver
vcs import src --skip-existing --input src/Universal_Robots_ROS2_Driver/Universal_Robots_ROS2_Driver.repos
rosdep install --ignore-src --from-paths src -y -r
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
```
11. Install the moveit package and dependencies. In the cocobots_ws directory run:
```
sudo apt-get install ros-foxy-moveit ros-foxy-warehouse-ros-mongo
``` 
<!-- 12. Create the connection between the PC and the robot. Connect the PC with the ethernet cable of the UR. Then open Network Settings and create a new Wired (Ethernet) connection with these settings. You may want to name this new connection UR or something similar:
```
IPv4
Manual
Address: 192.168.1.101
Netmask: 255.255.255.0
Gateway: 192.168.1.1
``` -->
12. To connect to the UR you have to be on the same network as the one of the lab (CL-Lab). Then run the launch file that starts the robot driver and the controllers:
```
ros2 launch ur_bringup ur_control.launch.py ur_type:=ur3e robot_ip:=192.168.0.4 launch_rviz:=true reverse_ip:=[your ip address. Find it with 'ipconfig'] limited:=true
```
13. Send some goal to the Joint Trajectory Controller by using a demo node from ros2_control_demos package by starting the following command in another terminal:
```
ros2 launch ur_bringup test_joint_trajectory_controller.launch.py
```
14. To test the driver with the example MoveIt-setup, first start the controllers with the command at [11] then start MoveIt.
```
# Open a new terminal and see running containers
docker ps
# Identify the container ID of ros2_webots, and connect to it
docker exec -it [container id] bash
ros2 launch ur_bringup ur_moveit.launch.py ur_type:=ur3e robot_ip:=192.168.0.4 launch_rviz:=true reverse_ip:=[your ip address. Find it with 'ipconfig']
```
15. To save the current state of the docker and be able to use it again
```
# Open a new terminal and see running containers
docker ps
# Identify the container ID of ros2_webots, and save its state
docker commit [container id] [container new name, eg ros2_webots_ur]
```

