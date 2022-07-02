### run, start, exec 


### create a new image (with all moveit pkgs installed)
```
# Open a new terminal and see running containers
docker ps
# Identify the container ID of ros2_webots, and save its state
docker commit [container id] [container new name, eg ros2_webots_ur]
```

### Editing Code inside the container with vscode
* To be able to edit code from within the container, run the container from a terminal:
```
docker run --gpus=all -it -e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix:rw ros2_webots
```
Open VSCode, download the 'Remote - Containers' extension, click on the green bottom-left button, select 'Attach to running container' and choose the running container