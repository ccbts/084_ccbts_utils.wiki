1) Launch the simulation:
    ```
    ros2 launch ccbts_webots ccbts_webots_moveit.py
    ```
    Then two windows will open: Webots and Rviz

    ![Webots](img/Webots_window.png)


    ![Rviz](img/rviz_window.png)

    This launch file uses the yaml file at `ccbts_webots/resource/spec.yml` to spawn the objects. For more information on how to add/edit objects through the yaml file, follow [these guidelines](https://github.com/ccbts/084_ccbts_utils/wiki/Webots-Objects-Spawner).

1) To start the **low level executor**, or run the **pick** and **place** state machines, follow [these guidelines](https://github.com/ccbts/084_ccbts_utils/wiki/Pick-and-Place).


1) To activate the vacuum gripper:
    ```
    ros2 topic pub /vacuum_pump_center std_msgs/Bool "{data: true}"
    ```

1) To deactivate the vacuum gripper:
    ```
    ros2 topic pub /vacuum_pump_center std_msgs/Bool "{data: false}"
    ```