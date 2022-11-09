# MoveIt

All the MoveIt tutorials for ROS2 can be found [here](https://moveit.picknik.ai/foxy/index.html).

For COCOBOTs, [the pymoveit2 package](https://github.com/AndrejOrsula/pymoveit2) has been used, that contains ROS action clients/servers to move the robot.

To manipulate the robot arm with moveit, make sure to run the MoveIt launch file:

```
ros2 launch ccbts_bringup ccbts_moveit.launch.py ur_type:=ur3e robot_ip:=192.168.0.4 reverse_ip:=<your IP address>
```
Replace the `<your IP address>` with your IP address.

To move the robot to a specific [x, y, z] coordinate:
```
ros2 run pymoveit2 ex_pose_goal.py --ros-args -p position:="[x, y, z]" -p quat_xyzw:="[x, y, z, w]" -p cartesian:=False
```
where position stands for the [x, y, z] vector and quat_xyzw the [x, y, z, w] quaternion vector

