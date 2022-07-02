## Starting v.s. Running a Container (& Finding Image/Container ID)
```bash
# To create a new container from a docker image
docker run <...many options...> <image-id>
# To figure out the image id
docker images ls -a

# To start a container which is not 
docker start -i <container-id>
# To figure out the container id
docker ps -a
```

## `docker exec` 
This is used for running a command in a running container. It comes in handy when you want to run different commands parallely in the same container. For example:
```bash 
# In a terminal, you have started a container and a command is being run 
# To run another command parallely, run in a new terminal:
docker exec -it <running-container-id> bash
# Then run any command in this terminal
```

## Create a New Image with the Existing Container
This is useful when you have modify the container and want to ship it to others.  
```bash
docker commit <container-id> <image-name>
```

## Editing Code inside the Container with VSCode
1. Once your docker is running, open VSCode
2. Download the 'Remote - Containers' extension 
3. click on the green bottom-left button, select 'Attach to running container' and choose the running container

You can now edit any code inside the container.