If you do not have the access to the real UR at the moment, or if you just want to test in a simulated robot, you may do the following:

1. Make sure you have started the X-Server. If not:
* For Ubuntu: `xhost +local:*` or `xhost +local:docker` (for docker) on Terminal
* For Mac: e.g. [XQuartz](https://www.xquartz.org/). To install and configure it, follow this [tutorial](https://affolter.net/running-a-docker-container-with-gui-on-mac-os/)
* For WSL: e.g. [VcXsrvs](https://sourceforge.net/projects/vcxsrv/). To configure it, follow this [tutorial](https://techcommunity.microsoft.com/t5/windows-dev-appconsult/running-wsl-gui-apps-on-windows-10/ba-p/1493242). 

2. [Only for Ubuntu & MacOS] Start the container if you haven't: 
```
docker start -i <container-id>
```
- If you don't know how to get the container id, please check out [Docker Tips](https://github.com/ccbts/084_ccbts_utils/wiki/Docker-Tips).

3. Run the launch file that starts the robot driver and the controllers with `use_fake_hardware` option:
```
ros2 launch ccbts_bringup ur_vgc10_control.launch.py ur_type:=ur3e robot_ip:=yyy.yyy.yyy.yyy use_fake_hardware:=true launch_rviz:=false limited:=true
```
4. Launch other nodes as if you are connected to a real ur on another terminal, e.g. [with](https://github.com/ccbts/084_ccbts_utils/wiki/with-MoveIt) or [without](https://github.com/ccbts/084_ccbts_utils/wiki/without-MoveIt) MoveIt. Eg, for moveit:
```
ros2 launch ccbts_bringup ccbts_moveit.launch.py ur_type:=ur3e robot_ip:="xxx.xxx" use_fake_hardware:=true launch_rviz:=true
```