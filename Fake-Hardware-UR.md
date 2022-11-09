If you do not have the access to the real UR at the moment, or if you just want to test in a simulated robot, you may do the following:

1) Run the launch file that starts the robot driver and the controllers with `use_fake_hardware` option:
```
ros2 launch ccbts_bringup ccbts_control.launch.py ur_type:=ur3e robot_ip:=yyy.yyy.yyy.yyy use_fake_hardware:=true launch_rviz:=false limited:=true
```

1) To start moveit with fake hardware option, run in another terminal:
```
ros2 launch ccbts_bringup ccbts_moveit.launch.py ur_type:=ur3e robot_ip:="xxx.xxx" use_fake_hardware:=true launch_rviz:=true
```