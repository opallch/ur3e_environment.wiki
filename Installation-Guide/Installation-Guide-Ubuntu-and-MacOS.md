A ROS2 Foxy (docker) setup with all the required dependencies for this project (and it will be updated on the go), coupled with Webots simulator R2022a in a Ubuntu 20.04 environment. The setup may work with or without GPU (follow the corresponding guidelines). 

### Prerequisites

These tools will be installed in step 3. Ignore it if they are already installed:

* [docker](https://docs.docker.com/engine/install/ubuntu/) (and make sure is running)
* [docker-compose](https://docs.docker.com/compose/install/)
* [docker-nvidia2](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) if on a **GPU-accelerated system**
* Xserver
    * For Ubuntu: `xhost +local:*` or `xhost +local:docker` (for docker) on Terminal
    * For Mac: e.g. [XQuartz](https://www.xquartz.org/). To install and configure it, follow this [tutorial](https://affolter.net/running-a-docker-container-with-gui-on-mac-os/)
  
### Set Up Docker containing ROS2 & Webots
After completing this section, you are able to run ROS2 and Webots in a docker container.

1. Open a terminal, create a folder in which you will save the dockerfiles, e.g. `ur3e_utilities`.
```
cd ~
mkdir ur3e_utilities
chown -R $USER:$USER /home/$USER/ur3e_utilities
cd ur3e_utilities
```
2. Git clone [this repository](https://github.com/ccbts/084_ccbts_utils) in the root of your workspace folder (ur3e_utilities):
```
git clone https://github.com/ccbts/084_ccbts_utils.git
```
3. Install the dependencies (skip this step if the dependencies have already been installed)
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
4. Add the user to the sudo group:
```
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
```
5. Build the docker:
* With GPU:
  ```
  docker-compose -f 084_ccbts_utils/webots_ros2/compose-ubuntu.yaml build
  ```
* Without GPU:
  ```
  docker-compose -f 084_ccbts_utils/webots_ros2/compose-ubuntu-nogpu.yaml build
  ```
6. Start the XServer:
* For Ubuntu: `xhost +local:*` or `xhost +local:docker` (for docker) on Terminal
* For Mac: e.g. [XQuartz](https://www.xquartz.org/). To install and configure it, follow this [tutorial](https://affolter.net/running-a-docker-container-with-gui-on-mac-os/). 

7. Run the docker (May need `sudo`):
* With GPU:
  ```
  docker run --gpus=all -it -e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix:rw -p 50001-50003:50001-50003 ros2_webots
  ```
* Without GPU:
  ```
  docker run --rm -it --user=root -e DISPLAY -e TERM   -e QT_X11_NO_MITSHM=1  -v /tmp/.X11-unix:/tmp/.X11-unix   -v /etc/localtime:/etc/localtime:ro  -p 50001-50003:50001-50003 ros2_webots
  ```

### Set Up Webots Environment Inside the Docker
After completing this section, you are able to launch the webots simulation in the docker container.

1. Clone [this repository](https://github.com/opallch/ur3e_environment.git):
```
cd ~/cocobots_ws/src/
git clone https://github.com/opallch/ur3e_environment.git
```
2. Build the cloned package:
```
cd ..
colcon build

```
3. Source the environment (remember to source everytime you open a new terminal!):
```
source install/local_setup.bash
```
4. Add python path:
```
export PYTHONPATH=${PYTHONPATH}:/home/${USER}/cocobots_ws/install/ur3e_environment/lib/python3.8/site-packages
```

To launch the simulation, see [here](https://github.com/opallch/ur3e_environment/wiki/Using-Webots-Environment).

### Set Up UR Driver & MoveIt
After completing this section, you are able to manipulate the Universal Robot arm from ROS2 in the docker container.

1. Install the UR driver and dependenies in the docker:
```
cd ~/cocobots_ws
git clone -b foxy https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver.git src/Universal_Robots_ROS2_Driver
vcs import src --skip-existing --input src/Universal_Robots_ROS2_Driver/Universal_Robots_ROS2_Driver.repos
rosdep update
rosdep install --ignore-src --from-paths src -y -r
```

2. Make sure your laptop is connected in the same network as the one of the lab (CL-Lab). 

3. Replace `{{SERVER_IP_REPLACE}}` of the file `cocobots_ws/src/Universal_Robots_ROS2_Driver/ur_robot_driver/resources/ros_control.urscript` with your host IP . If you don't know the host IP, check it with:
```
ifconfig
```

4. build the new packages and source the environment:
```
cd ~/cocobots_ws
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
```

5. Install the moveit package and dependencies:
```
sudo apt-get install ros-foxy-moveit ros-foxy-warehouse-ros-mongo
``` 

Take a look at [Getting Started with the Real UR](https://github.com/opallch/ur3e_environment/wiki/Getting-Started-with-the-Real-UR) to start manipulating the UR from ROS2.
