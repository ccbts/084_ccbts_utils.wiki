1) Launch the simulation:
    ```
    ros2 launch ccbts_webots ccbts_webots_moveit.py
    ```
    Then two windows will open: Webots and Rviz

    ![Webots](img/Webots_window.png)


    ![Rviz](img/rviz_window.png)

1) To start the **low level executor**, or run the **pick** and **place** state machines, follow [these guidelines](https://github.com/ccbts/084_ccbts_utils/wiki/State-Machines).

1) To move the robot to a specific [x, y, z] coordinate:
    ```
    ros2 run pymoveit2 ex_pose_goal.py --ros-args -p position:="[0.18, 0.37, 0.3]" -p quat_xyzw:="[0.70710678, 0.70710678, 0.0, 0.0]" -p cartesian:=False
    ```
    where position stands for the [x, y, z] vector and quat_xyzw the quaternion vector

1) To activate the vacuum gripper:
    ```
    ros2 topic pub /vacuum_pump_center std_msgs/Bool "{data: true}"
    ```

1) To deactivate the vacuum gripper:
    ```
    ros2 topic pub /vacuum_pump_center std_msgs/Bool "{data: false}"
    ```