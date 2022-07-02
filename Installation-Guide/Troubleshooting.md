## Troubleshooting
1. Error: package not found
  * Make sure to run 'source install/setup.bash'
2. Webots is not opening
  * Make sure DISPLAY had been set correctly by "echo $DISPLAY", and that you have an X server running
  * If it still doesn't work, run:
  ```
  export LIBGL_ALWAYS_INDIRECT=0
  ```
  * Segmentation fault, run this (which will force Webots to run on CPU):
  ```
  export LIBGL_ALWAYS_SOFTWARE=0
  ```
3. Could not load the Qt platform plugin “xcb” … even though it was found
  * Xserver error. Make sure you ran all the steps of the tutorial ([Windows](https://techcommunity.microsoft.com/t5/windows-dev-appconsult/running-wsl-gui-apps-on-windows-10/ba-p/1493242), [Mac](https://affolter.net/running-a-docker-container-with-gui-on-mac-os/)) for setting the Xserver, and that the DISPLAY variable has been set correctly
  * If running on MAC, try this before going through the tutorial
  ```
  socat TCP-LISTEN:6000,reuseaddr,fork UNIX-CLIENT:\"$DISPLAY\"
  ```
  * If running on WSL, try exporting this display:
  ```
  export DISPLAY=$(grep nameserver /etc/resolv.conf | awk '{print $2}'):0.0
  ```
  or this:
  ```
  export DISPLAY=$(route.exe print | grep 0.0.0.0 | head -1 | awk '{print $4}'):0.0
  ```
  * If running on Ubuntu:
  ```
  xhost +local:*
  ```
4. If the GUI tools don’t work (like rviz):
* Try using the environmental variable LIBGL_ALWAYS_INDIRECT:
```
export LIBGL_ALWAYS_INDIRECT=0
```
* ImportError: libQt5Core.so.5: cannot open shared object file: No such file or directory:
```
sudo strip --remove-section=.note.ABI-tag /usr/lib/x86_64-linux-gnu/libQt5Core.so.5
```