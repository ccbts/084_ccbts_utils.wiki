
1) To start the **low level executor** run the low_level_executor executable with -s for the Webots simulation or -r for the real robot:
    ```
    # For simulation
    python3 src/ccbts_ros2_api/low_level_executor_api/low_level_executor.py -s
    # For the real robot
    python3 src/ccbts_ros2_api/low_level_executor_api/low_level_executor.py -r
    ```
    Then you are able to run sequentially: 
    ```
    pick object_ID
    ```
    eg.
    ```
    pick 11587
    ```
    or 
    ```
    place hole_ID
    ```
    where object_ID and hole_ID refers to the IDs of the object or the hole respectively. For the IDs, check Rviz.
    Notice that for the case of a plate, then **place** two commands, the two holes on which the plate has to be aligned on: eg. 
    ```
    place A1 A2
    ```
    In case we want to place an object on top of another (second layer), just add `1` at the end:
    ```
    place A1 1
    or
    place A1 A2 1
    ```

    ![Pick and place](img/pick_place.gif)

1) To start the **pick** state machine, run:
    ```
    python3 src/ccbts_ros2_api/low_level_executor_api/pick.py 11479
    ```
    Note that you give as arguments the object ID. 

1) To start the **place** state machine, run:
    ```
    python3 src/ccbts_ros2_api/low_level_executor_api/place.py A1
    ```
    Note that you give as arguments the ID of the board in which the hole belongs to, followed by the n. of the hole (each board has 4 holes). 

1) To move the robot to a specific [x, y, z] coordinate:
    ```
    ros2 run pymoveit2 ex_pose_goal.py --ros-args -p position:="[0.18, 0.37, 0.3]" -p quat_xyzw:="[0.70710678, 0.70710678, 0.0, 0.0]" -p cartesian:=False
    ```
    where position stands for the [x, y, z] vector and quat_xyzw the quaternion vector

