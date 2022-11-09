# Troubleshooting

## ROS

* Unable to create `.ros/log` file
  * The docker needs to run on root privileges

* `libGL error: No matching fbConfigs or visuals found` :
  ```
  export LIBGL_ALWAYS_INDIRECT=1
  ``` 

* `libGL error: failed to load driver: swrast`:
  * Install `mesa-utils` and `libgl1-mesa-glx`

  ```
  sudo apt-get install -y mesa-utils libgl1-mesa-glx
  ```

* If the GUI tools don’t work (eg Rviz2 doesn't visualize the meshes):
  ```
  LIBGL_ALWAYS_SOFTWARE=true
  LIBGL_ALWAYS_INDIRECT=0
  ```

* `ros2 topic/node/action list` doesn't run properly:
  ```
  ros2 daemon stop
  ros2 daemon start
  ```

* The node is not terminating, when it was supposed to run once:

  * Make sure to `spin_once` in a multi-threaded executor, and give the node a `Reentrant callback`

* `Error: package not found`
  * Make sure to run `source install/setup.bash`


## Webots

* OpenGL renderer of Webots is not Nvidia:
  ```
  sudo add-apt-repository ppa:kisak/kisak-mesa
  sudo apt update && sudo apt upgrade -y
  ```

* Webots is not opening or displays a black screen

  * Make sure DISPLAY had been set correctly by "echo $DISPLAY", and that Xserver is configured and runs properly.
  * If it still doesn't work, run:
  ```
  export LIBGL_ALWAYS_INDIRECT=0
  ```
  * Segmentation fault, run this (which will force Webots to run on CPU):
  ```
  export LIBGL_ALWAYS_SOFTWARE=0
  ```
  * Make sure these [environment variables](https://www.cyberbotics.com/doc/guide/running-extern-robot-controllers?version=master&tab-os=linux#environment-variables) are set correctly
  * Make sure the system run on OpenGL > 3.3

* `Undefined symbol: _ZNK6webots5Robot7getTypeEv` or `Controller not found`
  * Make sure to set `PYTHONPATH` and `LD_LIBRARY_PATH` [correctly](https://cyberbotics.com/doc/guide/running-extern-robot-controllers?tab-os=linux#environment-variables)
  * Try this [fix](https://github.com/cyberbotics/webots_ros2/issues/420#issuecomment-1075070773)


* `Could not load the Qt platform plugin “xcb” … even though it was found`:
  * Make sure DISPLAY had been set correctly by "echo $DISPLAY", and that Xserver is configured and runs properly (Do not choose the `Native OpenGL` option).
  * If running on MAC, try this:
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

## UR

* To troubleshoot the UR, you may need to enter the UR via ssh:
  ```
  ssh <user>@<robot's IP> (eg. root@192.168.0.4)
  ```
  Password: `easybot` 

  And ping the PC's IP.

* To test the connection:
  ```
  nc <IP> <port>
  ```

* To test the port:
  ```
  nc -lk 50002
  ```

* If the robot doesn't move via ROS, make sure you have replaced `{{SERVER_IP_REPLACE}}` of the file `ur_driver_ws/src/Universal_Robots_ROS2_Driver/ur_robot_driver/resources/ros_control.urscript` with `"<your host IP>"`, and that `script_sender_port` of `vgc10_description/urdf/ur.ros2_control.xacro` is set the same as the external control port (29999 for remote control, 50002 for external control, 30002 for secondary programs). 

* If the state machine for moving and grasping stopped working, stop and play the program again, or check the teach pendant (maybe it stopped by itself).

* Connection to reverse interface dropped:

  * By the time of development, that was a known issue for UR ROS2 drivers. Follow [this issue](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/issues/534) for a fix.


## MoveIt

* If the robot stopped unexpectedly, or didn't move at all, it may be MoveIt error. MoveIt runs on a multi-threaded executor, and in dockerized containers, such as COCOBOT's, publishing may be slow, restricting it from executing real-time, forcing it to stop. This is a known problem for ROS2 in containers. Follow [this issue](https://github.com/ros2/rclcpp/issues/1487) for a fix. 

* If MoveIt fails to fetch the robot state:

  * Make sure the namespace has been set correctly.
  * Make sure to use `sim_time` in the launch file of MoveIt, if it runs on a simulation.

