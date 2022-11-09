# Joint Trajectory Controller

To manipulate the robot arm with Joint Trajectory Controller, use the demo node from `ros2_control_demos` package (without moveit). Run:

```
ros2 launch ccbts_bringup test_joint_trajectory_controller.launch.py
```

Notice: If you want to build a package for manipulating the UR (without using moveIt), you may want to take a look at this [demo package](https://github.com/opallch/my_controller). 

To know more about the UR manipulation with ROS (without using moveIt), checkout the documentations on [`joint_trajectory_controller`](https://control.ros.org/master/doc/ros2_controllers/joint_trajectory_controller/doc/userdoc.html) and [`joint_state_broadcaster`](https://control.ros.org/master/doc/ros2_controllers/joint_state_broadcaster/doc/userdoc.html).

