**NOTE:** This page shows you how to manipulate the real UR. If you do not have the access to the real UR at the moment, you may also work only with the rviz simluation by using the [Fake Hardware Option](https://github.com/ccbts/084_ccbts_utils/wiki/Fake-Hardware).

There are currently two ways to manipulate the robot arm: Moveit and Joint Trajectory Controller.

- By using Moveit, we are able to give the robot [x, y, z] coordinates and Moveit will do the required computations to find the optimal inverse kinematics trajectory for all the 6 joints of the robot, towards the goal.

- With Joint Trajectory Controller we are able to control all the six joints of the robot arm. Manipulating a robot arm in the joint space however is a quite difficult task. For that reason it is not preferred against Moveit. It is possible though, to plan a trajectory using Moveit, and then execute it via the Joint Trajectory Controller.


## Steps

1) Make sure your laptop and the robot is connected to the same network. 

1) Until the UR ROS2 drivers are upgraded to be fully compatible with workers, make sure you have replaced `{{SERVER_IP_REPLACE}}` of the file `ur_driver_ws/src/Universal_Robots_ROS2_Driver/ur_robot_driver/resources/ros_control.urscript` with `"<your host IP>"`.
    - If you don't know your IP-address, you can check it with:
    ```
    ifconfig
    ```

1) Make sure that you installed the [required URCap in the UR robot](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/tree/foxy#hardware-setup). 

1) Run the launch file that starts the robot driver and the controllers (on WSL or in Docker for Ubuntu & MacOS):
    ```
    ros2 launch ccbts_bringup ccbts_control.launch.py ur_type:=ur3e robot_ip:=192.168.0.4 launch_rviz:=true reverse_ip:=<your IP address> limited:=true
    ```
    Make sure you replace the `<your IP address>` with your IP address.

1) On the UR, run the external control program. Make sure the external control program has the right IP and port address.

1) To manipulate the robot arm with moveit, run:
    ```
    ros2 launch ccbts_bringup ccbts_moveit.launch.py ur_type:=ur3e robot_ip:=192.168.0.4 launch_rviz:=true reverse_ip:=<your IP address>
    ```
    Where again you replace the `<your IP address>` with your IP address.

1) To manipulate the robot arm with Joint Trajectory Controller, use the demo node from `ros2_control_demos` package (without moveit). Run:

    ```
    ros2 launch ccbts_bringup test_joint_trajectory_controller.launch.py
    ```

    Notice: If you want to build a package for manipulating the ur (without using moveIt), you may want to take a look at this [demo package](https://github.com/opallch/my_controller). To know more about the ur manipulation with ROS (without using moveIt), checkout the documentations on [`joint_trajectory_controller`](https://control.ros.org/master/doc/ros2_controllers/joint_trajectory_controller/doc/userdoc.html) and [`joint_state_broadcaster`](https://control.ros.org/master/doc/ros2_controllers/joint_state_broadcaster/doc/userdoc.html).

