This repository consists of guidelines to setup ROS2 and Webots with a UR3e simulation environment. 

## System requirements

It is highly recommended to run Webots on a supported [GPU](https://www.cyberbotics.com/doc/guide/system-requirements), however, it can also work without a graphics card.
For this, make sure you have, or update to the latest GPU drives from [here](https://www.nvidia.com/download/index.aspx), and that your system has at least **OpenGL 3.3**.

The following operating systems are supported:
* Linux (preferred)
* Mac (it doesn't work on some older Macs or older macOS due to limited support of OpenGL)
* Windows through Windows Subsystem for Linux (WSL). To install WSL, follow these [guidelines](https://docs.microsoft.com/en-us/windows/wsl/install). A current limitation is that [nvidia-docker2](https://docs.nvidia.com/cuda/wsl-user-guide/index.html#known-limitations-for-linux-cuda-apps) for WSL is still under development and for that reason ROS2 and Webots can only be installed through docker without GPU support. For a GPU system a bash script will be provided instead of docker. 

## Installation guidelines

Please follow the right installation guide for your system:
* **I. ROS2 Foxy - Webots on Ubuntu or Mac (with or without GPU)** ; or
* **II. ROS2 Foxy - Webots on WSL (with or without GPU)**