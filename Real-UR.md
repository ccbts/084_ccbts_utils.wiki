**NOTE:** This page shows you how to manipulate the real UR. If you do not have the access to the real UR at the moment, you may also work only with the rviz simluation by using the [Fake Hardware Option](https://github.com/ccbts/084_ccbts_utils/wiki/Fake-Hardware-UR).

There are currently two ways to manipulate the robot arm: Moveit and Joint Trajectory Controller.

- By using Moveit (preferred option), we are able to give the robot [x, y, z] coordinates and Moveit will do the required computations to find the optimal inverse kinematics trajectory for all the 6 joints of the robot, towards the goal.

- With Joint Trajectory Controller we are able to control all the six joints of the robot arm. Manipulating a robot arm in the joint space however is a quite difficult task. For that reason it is not preferred against Moveit. It is possible though, to plan a trajectory using Moveit, and then execute it via the Joint Trajectory Controller.


## Steps

1) Make sure your PC and the robot is connected to the same network. 

1) Until the UR ROS2 drivers are upgraded to be fully compatible with ROS2, make sure you have replaced `{{SERVER_IP_REPLACE}}` of the file `ur_driver_ws/src/Universal_Robots_ROS2_Driver/ur_robot_driver/resources/ros_control.urscript` with `"<your host IP>"`, and that `script_sender_port` of `vgc10_description/urdf/ur.ros2_control.xacro` is set the same as the external control port (29999 for remote control, 50002 for external control, 30002 for secondary programs). 
    - If you don't know your IP-address, you can check it with:
    ```
    ifconfig
    ```

1) Make sure that you installed the [External Control](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/tree/foxy#hardware-setup) and the [VGC10](https://onrobot.com/en/downloads) (Product > VGC10 > Quick Changer > No Bracket > No Eyes > Universal Robots > Software > Latest > URCap). To verify, navigate to `Settings > System > URCaps` menu. There, the `External Control` and `OnRobot` URCaps should be listed.

1) On the teach pendant, select `Open > Program` and make sure that the `external_control_ip08.urp`, `grip.urp` and `release.urp` programs are listed. If not, do the following steps:

    1) Navigate to the `Program` tab, and add `URCaps>External Control`. Save it as `external_control_ip08.urp`.

    1) Similarly, navigate to the `Program` tab, and add `URCaps>VG Grip`. Save it as `grip.urp`.

    1) Navigate to the `Program` tab, and add `URCaps>VG Release`. Save it as `release.urp`.

1) On the `Installation` tab of the UR's Teach Pendant, make sure that the Host IP address matches the PC's one, that the port is set to `29999`, and that no program is running already. Then, choose the `Remote Control` mode. 

1) Run the launch file that starts the robot driver and the controllers (on WSL or in Docker for Ubuntu & MacOS):
    ```
    ros2 launch ccbts_bringup ccbts_control.launch.py ur_type:=ur3e robot_ip:=192.168.0.4 reverse_ip:=<your IP address> limited:=true
    ```
    Make sure you replace the `<your IP address>` with your IP address.

**Alternatively**, the `Local Control` mode can also be used to control and move the UR. However, the gripping function only works with the `Remote Control` mode. In case we only want to move the arm (and not control the gripper) we can also control it via the `Local Control` mode. For the `Local Control` mode, please note that the `ccbts_control` has to launch first, then activate the `External Control` program on the UR, and then launch the `ccbts_moveit` launch file.


1) Then follow either the MoveIt, or the Joint Trajectory Controller guidelines, to control the robot:

* [MoveIt](https://github.com/ccbts/084_ccbts_utils/wiki/MoveIt)
* [Joint Trajectory Controller](https://github.com/ccbts/084_ccbts_utils/wiki/Joint-Trajectory-Controller)
