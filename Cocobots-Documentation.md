# Additional COCOBOTs Documentation

## **Hardware**

### **3D Printed Objects**

Requirements:

- Be able to grasp all the objects only on top-down approach. That would mean that at least a 0.5\*0.5cm of flat surface is needed on the top side of each object. 
    - In that case, the nuts and washers are graspable but only by their ring side. Therefore, the walls of the washers and nuts must be increased.
    - Plates (and boards) were designed with grooves, to fix their position when placed on the board, or on top of other objects (nuts).
- The range of UR3e is 50cm. Thus, the objects must be designed small enough to be place both the source and target board within reach of the robot, but with big enough surface to make them graspable.
    - The stem of the screws was designed smaller, for smaller holes of the board, plate, washers and nuts, to bring down their total size. The head of the screws was designed big enough for grasping.
<br> 

The final design of the objects can be found in the [ccbts_objects](https://github.com/ccbts/088_ccbts_objects) repository. The repository is divided in three folders: **CAD**, **STL** and **imgs**.

**CAD** folder contains the CAD files of all the objects, in a `.sldprt` (Solidworks) format. [FreeCAD](https://www.freecadweb.org/) is an open source 3d design editor, to create new CAD files, however it cannot edit .sldprt files.

**STL** file contains two subfolders. The **3DPrints** subfolder contains the `.stl` files for 3D Printing, while the **Webots** subfolder contains the `.stl` files to be used for Webots. The differences between the two types of STL, are that 3DPrints STL files are designed on the `mm` metric unit, while for Webots in `m`. Also, the export to stl for 3D printing, needs higher resolution (number of triangles) than Webots for higher printing accuracy, and for lower CPU needs of Webots.

In the **imgs** folder, there are some images of the designed objects.

<details>

<summary>
<b>Make a new 3D-Printing Order</b>
</summary>

To place a new order for 3D printed parts, follow these steps:
1) Navigate to the [CraftCloud website](https://craftcloud3d.com/upload)
1) Upload the desired `stl` objects locates in the [3DPrints](https://github.com/ccbts/088_ccbts_objects/tree/master/STL/3DPrints) folder, in a `mm` format.
1) Choose **PLA** with **Standard** finishing, and the desired color.
1) Choose the most suitable shipping option.

</details>


### **Universal Robot arm (UR3e)**

- Potsdam owns a **UR3e**, with reach 50cm, and Synergeticon a **UR5e** with reach 85cm.
<br> 

### **VGC10 Vacuum Gripper**

Requirements:

- The **d15mm grip** of the vacuum gripper seems to be the most suitable as it grips a bigger variety of sizes/shapes of objects.
- With this grip, a pressure of **10inHg** seems to be the lowest possible for a firm grip. Make it **15inHg** for assurance.
- **Smooth surface** is preferable
<br> 

## **Software**

### **Requirements**

- Real-time handling of sensor/motion data (camera, microphone, speaker, robot joints). 
    - Need for a uniform handling of the data.
- Protocols for data transfering between different parts of the system (eg, from camera reading to robotic arm module).
    **The most suitable solution for these needs is ROS**
- GPU with OpenGL support
    - For better performance of Webots
- Dockerized project.
    - For GPU, Nvidia docker 2 is needed, with OpenGL support. Even though there exists an Nvidia docker for Windows (WSL2), it currently does not support OpenGL. For that reason a **Linux system is preferred**.
    - Docker Desktop > 3.1.0, for support of WSL2 GPU Paravirtualization (GPU-PV) on NVIDIA GPUs


- Note: It is possible to install in Windows via WSL or WSL2 (Ubuntu 20.04). WSL2 preferred but Webots is not supported on Windows 11 by this time. To enable NVIDIA CUDA on WSL, it needs Windows 10 21H2. 
<br> 
<br> 

### **Software Specifications**
<br> 


| **OS** | Preferably **Linux - Ubuntu 20.04** (May also work on Windows 10 21H2 (WSL2) and Mac) |
| --- | --- |
| **NVIDIA** | Needed for Webots ( Tested on **NVIDIA GeForce RTX 3060 GPU**) |
| **CUDA** | **11.6** |
| **NVIDIA Driver** | **(Game Ready Driver) 511.79** |
| **Docker** | **4.5 (20.10.12)** |
| **Nvidia docker2** | **2.9.1-1 with OpenGL support** (Currently only Linux and Mac support)|
| **ROS2** | **Foxy** [**base**](https://ros.org/reps/rep-2001.html#id16) |
| **Webots** | **R2022a (only on Windows 8,10)** |
|
 |

<br> 


### **ROS**

<details>

<summary>
<b> Why ROS </b>
</summary>




- COCOBOTs is a complex project, incorporating data from various sensors and actuators. These data, undergo through further consuming processing like computer vision, natural language processing, optimization control or sampling-based algorithms (RRT, PRM etc). The pro- and post-processing increases the latency, with the risk of dropping data and not achieving real-time. ROS ensures the real-time behavior of the project, without dropping important information.
- ROS easily integrates with existing software to bring its tools to the problem.
- It is language-agnostic (C++, Python)
- 100 \% Open source
- Strong industry and academic research support
- Existing packages for most of the tasks (robotic arm manipulation, object detection, visualization etc)
- It has or integrates well, with great simulation/visualization tools (Rviz, Webots etc)
</details>
<br> 

<details>

<summary>
<b> Benefits of ROS2 rather than ROS1 </b>
</summary>

- Improved security (Tunable Data Distribution Service (DDS) middleware)
- Improved communication between nodes
- Nodes (Less internal data transfer, Decreased latency)
- There is [ROS on Windows](https://ms-iot.github.io/ROSOnWindows/GettingStarted/SetupRos2.html)
</details>

<br> 

<details>

<summary>
<b> ROS dependencies </b>
</summary>

- [UR ROS2 driver](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver)
- [UR ROS2 description](https://github.com/UniversalRobots/Universal_Robots_ROS2_Description)
- [Webots ROS2 drivers](https://github.com/cyberbotics/webots_ros2)
- MoveIt:
  - [MoveIt2](https://github.com/ros-planning/moveit2)
  - [pymoveit2](https://moveit.picknik.ai/foxy/index.html): A Python wrapper for moveit2
- SMACH:
  - [Smach](https://github.com/DeepX-inc/executive_smach)
  - [Smach visualization](https://github.com/DeepX-inc/executive_smach_visualization)

</details>

<br> 

<details>

<summary>
<b> Useful ROS2 tutorials and repositories </b>
</summary>


- [Webots ROS2 Tutorials](https://github.com/cyberbotics/webots_ros2/wiki/Tutorials)
- [ROS Industrial Training](https://industrial-training-master.readthedocs.io/en/foxy/index.html)
- [MoveIt Pick and Place Example](https://roboticscasual.com/ros-tutorial-pick-and-place-task-with-the-moveit-c-interface/) 
- [MoveIt with camera](https://roboticscasual.com/ros-tutorial-how-to-use-opencv-in-a-robot-pick-and-place-task-for-computer-vision/)
- [Setting-up a Robot Simulation](https://docs.ros.org/en/foxy/Tutorials/Advanced/Simulators/Webots.html)
</details>


<br> 
<br> 


### **Webots**
<br> 

Webots was chosen as the project simulation due to its extensive support for ROS2. It comes however with its own limitations since it needs a strong processing power for better results and graphics card. 

In the simulation, an industrial environment is launched, with a UR3e robot and boards and objects for pick place in each side.

For the VGC10 gripper there were not Webots drivers by the time of development, thus it was developed custom. To simulate the suction gripping behavior, a [Connector](https://cyberbotics.com/doc/reference/connector) Webots node was used.
<br> 
<br> 

<details>

<summary>
<b> Webots ROS2 Controller </b>
</summary>


The controller is the node that controls the behavior of any robot in a Webots simulation. It must be located under the subfolder with the same name as the project folder, in this case `ccbts_webots`. Each robot must have only one controller, thus only **one ROS node**. All the required capabilities must be below the same controller node. 

Also, for the controller to work, the `URDF` and `proto` of the robot must have the same robot name. 
</details>

<br> 

<details>

<summary>
<b> Examples of Webots Controllers </b>
</summary>


* [CAIRO Racer](https://github.com/DavidKopalaCU/CAIRO-Racer/blob/dd9a56cffe15730fb5bbf3047b0b37f01283abf4/deepracer_ws/src/webots_ros2_utils/webots_ros2_utils/ros2_supervisor.py)
* [Memristor Eurobot Platform](https://github.com/memristor/mep3/tree/9b43388ba7ec8db08370a01120aa3606ffd28545/mep3_simulation)
* [Eurobot Bachelor Project](https://github.com/lazicdanilo/bachelor-project)
* [Wolfgang-OP robot](https://github.com/bit-bots/wolfgang_robot/tree/a4bc757580f441552098e42198e72e4f5c60346a/wolfgang_webots_sim)
* [Soccerbot](https://github.com/utra-robosoccer/soccerbot/tree/4bff2f58ba2c9e5bc281e3d43e48fc150a3db9ad/soccer_webots)
* [Simple Webots project](https://github.com/09ubberboy90/simple_webot_ros2/tree/149627e4e17c1c15d82ea058dfb6800d3536c0e9/webots_driver)
</details>

<br> 

### **UR**

The UR has its own drivers for the [real robot](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver) as well as a tutorial and visualization files for [Webots](https://github.com/cyberbotics/webots_ros2/tree/master/webots_ros2_universal_robot).

Both however, were recently published by the time of development, and were still under development, causing some connection issues. The [issues](https://github.com/ccbts/084_ccbts_utils/issues) section addresses them.

For the real UR to be controlled by an external source (ROS), the [External Control URCap](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/blob/main/ur_robot_driver/doc/installation/install_urcap_e_series.rst) has to be installed.

To be able to control the UR via PC, make sure that the UR is connected to the same network as the PC (through an ethernet cable to ensure real-time control). Navigate to `Settings > System > Network` and set or verify the UR's IP address. On the PC, ping the UR's IP address to verify the connection.

On the UR's teach pendant, choose `Installation tab>URCaps>External Control`, and set the PC's IP address as `Host IP`, and for port choose `29999` for the remote control mode, `50002` for the local control mode, or `30002` for secondary programs.

To control the UR, the `External Control` program has to run. There are two ways to run this program and eventually control the UR, Remote and Local Control mode.

* **Remote Control Mode (recommended)**

    To control the UR via the `External Control` option in `Remote Control` mode, on the UR's teach pendant select `Remote Control`. Then follow [these guidelines](https://github.com/ccbts/084_ccbts_utils/wiki/Real-UR).

* **Local Control Mode**

    To control the UR via the `External Control` option in `Local Control` mode, on the UR's teach pendant select `Local Control`, navigate to the `Program` tab, and add `URCaps>External Control`. Ensure that it has the same IP as the PC's one, and play the program. 
    
    Then you are able to control the robot with [MoveIt (ROS)](https://github.com/ccbts/084_ccbts_utils/wiki/MoveIt), [Joint Trajectory Controller (ROS)](https://github.com/ccbts/084_ccbts_utils/wiki/Joint-Trajectory-Controller) or Python. For Python, [this tutorial](https://www.zacobria.com/universal-robots-knowledge-base-tech-support-forum-hints-tips-cb2-cb3/index.php/ur-script-send-commands-from-host-pc-to-robot-via-socket-connection/) can be used as a reference.

Until this issue is fixed by the UR ROS2 drivers, make sure that the `script_sender_port` parameter of `vgc10_description/urdf/ur.ros2_control.xacro` is set to the correct port (29999, 50002 or 30002).

All the ROS services to control the UR, can be found [here](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/blob/master/ur_robot_driver/doc/ROS_INTERFACE.md#ur_robot_driver_node).

For example, to load a saved program from the terminal, make sure the UR is connected to Remote Control mode, and run:
```
ros2 service call /dashboard_client/load_program ur_dashboard_msgs/srv/Load "{filename: "/programs/external_control_ip08.urp"}"
```
Now the program is loaded. To play the program from the terminal:
```
ros2 service call /dashboard_client/play std_srvs/srv/Trigger {}
```
And to stop the program from the terminal:
```
ros2 service call /dashboard_client/stop std_srvs/srv/Trigger {}
```
<br> 
<br> 

### **VGC10 Gripper**
<br> 

A manual for the use of the VGC10 gripper can be downloaded [here](https://onrobot.com/en/downloads) (Product > VGC10 > Quick Changer > No Bracket > No Eyes > Universal Robots > Software > Latest > Manual).

The VGC10 gripper by the time of development, did not have support for ROS. To work around this problem, we used the `URDF` and `STL` description of the [onrobot_vgc10_visualization](https://github.com/Osaka-University-Harada-Laboratory/onrobot/tree/main/onrobot_vgc10_visualization) package for visualization, and controlled it independently for Webots and for the real robot. [This URDF](https://github.com/zeidk/mobile_manipulation_809e/blob/2a71271e0af6afffce6faf44852527f1e968cc48/rbkairos_common/rbkairos_description/robots/versions/rbkairos_ur10_vgc10.urdf.xacro) was also used as a reference to visually attach the VGC10 on the UR, ensuring there are no collisions between the two parts, when calculating a trajectory.
<br> 

<details>

<summary>
<b> Simulated VGC10 Gripper (Webots) </b>
</summary>


To simulate the suction gripping behavior in Webots, a [Connector](https://cyberbotics.com/doc/reference/connector) Webots node was used. Connector nodes are used to simulate mechanical docking systems, or any other type of device, that can dynamically create a physical link (or connection) with another device of the same type. This is useful, for example, to allow some object equipped with a "passive" connector to be grasped by a robotic gripper equipped with a corresponding active connector. Thus, an active connector was attached in the end-effector of the UR robot (VGC10 gripper), and a passive connector on each pick and place object.

* Example of Vacuum gripper driver
    *   [Mep3 Simulation](https://github.com/memristor/mep3/blob/9b43388ba7ec8db08370a01120aa3606ffd28545/mep3_simulation/mep3_simulation/webots_vacuum_pump_driver.py)

</details>

<details>

<summary>
<b> Real VGC10 Gripper </b>
</summary>

There are three ways to control the VGC10 gripper, mounted on a UR:
* Local: Through the **URCaps**.
* Remote: 
    * **URScript** via Python. 
        * Via [modbus](https://github.com/Osaka-University-Harada-Laboratory/onrobot/tree/main/onrobot_vg_modbus_tcp). These are only to be used as a reference. They cannot directly be used, since it needs an OnRobot Compute Box.
        * Via [socket](https://www.zacobria.com/universal-robots-knowledge-base-tech-support-forum-hints-tips-cb2-cb3/index.php/ur-script-send-commands-from-host-pc-to-robot-via-socket-connection/) (also check [here](https://github.com/cwsfa/onrobot-api)). This method however, doesn't pair well with ROS.
    * Via the **dashboard_client** of UR ROS drivers, given that the desired programs (grip.urp, release.urp) are already saved in the teach pendant. Follow [these guidelines](https://github.com/ccbts/084_ccbts_utils/wiki/Real-UR) to control via ROS.

The VGC10 drivers were re-designed for [ROS2](https://github.com/alexandrosnic/vgc10_ros2_drivers), based on [this ROS1 package](https://github.com/Osaka-University-Harada-Laboratory/onrobot) for future reference.

</details>

<br> 
<br> 




### **COCOBOTs Repositories**
<br> 

The COCOBOTs project consists of the following custom repositories:
* [084_ccbts_utils](https://github.com/ccbts/084_ccbts_utils)
* [093_ccbts_api](https://github.com/ccbts/093_ccbts_api)
* [092_ccbts_bringup](https://github.com/ccbts/092_ccbts_bringup)
* [088_ccbts_objects](https://github.com/ccbts/088_ccbts_objects)
* [085_ccbts_env](https://github.com/ccbts/085_ccbts_env)

<details>

<summary>
<b> 084_ccbts_utils </b>
</summary>


This repository contains all the required tools needed for the project. It's build on top of a ROS2 - Webots container, and it's installed with `make`. It also installs all the required repositories and packages and builds the workspace. It has all the important documentation to run and maintain the project.
</details>

<details>

<summary>
<b> 093_ccbts_api </b>
</summary>


This repository contains all the API subpackages to bridge ROS with external sources such as Python. In particular, it contains the `ccbts_api`, `ccbts_api_msgs`, `ccbts_api_py`, `ccbts_cv`, `ccbts_moveit_config`, `ccbts_state_machines` and `low_level_executor_api` packages, whose functionality is described below. These packages are installed automatically, following the installation guide.
</details>

<details>

<summary>
<b> 092_ccbts_bringup </b>
</summary>


This repository contains the launch files for the real or fake-hardware robot. Its functionality is described below. It's installed automatically, following the installation guide.
</details>

<details>

<summary>
<b> 088_ccbts_objects </b>
</summary>


This repository contains all the data needed for the objects used for pick and place. <br />
The `CAD` folder contains the `CAD` files, in a `.slprt` format (Solidworks) for editing. <br />
The `STL` folder contains the `3DPrints` folder with `.stl` files used to 3D print the objects, and the `Webots` folder with the `.stl` files specific for Webots. Please note, that the `.stl` files contained in each folder are different, and specifically parametrized for the application (3D print and Webots) thus shouldn't be merged.
</details>

<details>

<summary>
<b> 085_ccbts_env </b>
</summary>


Last, the `085_ccbts_env` is the repository for the Webots simulation. Its functionality is described below. It's installed automatically, following the installation guide.
</details>

<br> 
<br> 

### **Project Structure**

The structure of the project is the following:

```
├── dai_ws
├── ur_driver_ws
├── webots_ros2
├── cocobots_ws
│ ├── build
│ ├── install
│ └── src
│      ├── ccbts
│      ├── ccbts_bringup
│      ├── ccbts_ros2_api
│      ├── ccbts_webots
│      ├── executive_smach
│      ├── pymoveit2
└──    └── vgc10_driver


```
* `dai_ws` refers to the workspace controlling the Luxonis OAK-D Lite Camera.
* `ur_driver_ws` refers to the drivers of the UR.
* `webots_ros2` is the the Webots' ROS2 workspace, and 
* `cocobots_ws` refers to the main workspace of COCOBOTs.
* Every ROS workspace has a `build` and `install` folders that are created after running `colcon build` under the workspace.
* The `src` folder contains the different packages needed for the project to run.
<br> 
<br> 

<!-- #### <span style="font-weight:700;font-size:20px"> Packages </span> -->
#### **Packages**

The `cocobots_ws` consists of the following packages:
* ccbts
* ccbts_bringup
* ccbts_ros2_api
* ccbts_webots
* executive_smach
* pymoveit2
* vgc10_driver

The usage of each package is described below:
<!-- ##### <span style="font-weight:700;font-size:20px"> ccbts </span> -->

* **ccbts**

    The ccbts package contains all the wiki and docker related information of the project.

* **ccbts_bringup**

    The ccbts_bringup contains the launch files for the real or fake-hardware robot. Specifically, in the `launch` folder: 
    * the `ccbts_control.launch.py` file launches the control node, the hardware and dashboard interface and the joint state broadcaster of the UR.
    * the `ccbts_moveit.launch.py` file launches the `MoveIt` related packages for robotic arm manipulation, for the pick and place commands.

* **ccbts_ros2_api**

    The ccbts_ros2_api contains all the necessary API sub-packages needed, to control the ROS-powered UR, via other sources (such as Python).
    In particular:
    * ccbts_api [Deprecated]: Contains the moveit action servers and clients to move the joints of the robot. Currently is not used. The `pymoveit2` package is used instead.
    * ccbts_api_msgs: Contains the custom ROS messages used for the move and grip acton servers/clients.
    * ccbts_api_py: Contains the Python move and grip action servers and clients. Currently the only client in use, is the `ex_pose_goal`. The rest can be used as a reference in case of development of new move and grip action servers/clients.
    *  **ccbts_cv**: The package for interacting with the computer vision (CV) module. The CV module, outputs a yaml file in the `ccbts_cv/exports/` directory, called `cv_export.yaml`, with the position and orientation of all the detected objects. The executable `objectID_to_position_transform.py` gets as an input, the yaml file, transforms the ID of each object to position and orientation and publishes these data in the `objects_pose_broadcaster` and `holes_pose_broadcaster` ROS topics to be used for the pick and place task. Furthermore, it publishes the object and hole markers, along with some text information, in Rviz through the `objects_pose_visualizer` and `holes_pose_visualizer` ROS topics.
    * ccbts_moveit_config: Contains all the Moveit configuration, adjusted for our use-case for COCOBOTs.
    * **ccbts_state_machines**: This package contains all the state machines needed for a pick and place task. In particular:
        * **pick_sm.py**: The pick state machine for the real robot. It executes the following states:
            1) Activates the UR's external control node, to be able to control the UR from an external source (not from the dashboard).
            1) Transforms the ID input to the state machine into a position and orientation of the object, and passes it to Moveit.
            1) Uses MoveIt to move few cm above the desired object.
            1) Moves exactly above the object, to a pre-grasp state.
            1) Enables the vacuum gripper to grasp the object.
            1) Moves few cm up, to a post-grasp state.
            1) And deactivates the external control program of the UR dashboard
        * **place_sm.py**: The place state machine for the real robot. It executes the same states as `pick_sm`, with the only difference that it transforms the ID of one or two (for plates) holes to their respective positions, and can also get as argument the `second_layer` option, in case of stacking objects on top of others.
        * **pick_webots_sm.py**: The pick state machine for the simulated robot in Webots. It executes the same states as `pick_sm`, without activating or disabling the external control program
        * **place_webots_sm.py**: The place state machine for the simulated robot in Webots. It executes the same states as `place_sm`, without activating or disabling the external control program
    * **low_level_executor_api**: As the name suggests, this package is the low level executor api, bridging ROS with Python. The `low_level_executor_api.py` powers up the pick/place state machines of the real robot if is being given the `-r` argument, or the simulated one with `-s`. Further use of the low level executor can be found [here](https://github.com/ccbts/084_ccbts_utils/wiki/Pick-and-Place).

* **ccbts_webots**

    The ccbts_webots package contains all the necessary files for the Webots Simulation. It has the following structure:

    ```
    ├── ccbts_webots
    │ ├── ccbts_webots
    │      ├── grip_webots_action_server.py
    │      ├── spawner.py
    │      └── ur_webots_controller.py
    │ ├── launch
    │      ├── ccbts_webots_launch.py
    │      ├── ccbts_webots_moveit.py
    │      └── ccbts_webots_robot_model.py
    │ ├── protos
    │      ├── stl/
    │      ├── UR3e/
    │      ├── UR5e/
    │      └── <...>.proto
    │ ├── resource
    │ ├── rviz
    │ ├── test
    │ └── worlds
    └──    └── factory.wbt
    ```

    * ccbts_webots: The ccbts_webots folder contains the main controller and spawner of the objects.
        * The `spawner.py` spawns the objects contained in the `resource/spec.yml`. For more information on how it works, have a look [here](https://github.com/ccbts/084_ccbts_utils/wiki/Webots-Objects-Spawner)
        * The `ur_webots_controller`, is the main controller of the simulation. It first uses the `spawner.py` to spawn the objects in the environment. Then it gets input data from Webots, to extract and visualize the objects' names, positions, orientations, and assign IDs, in a similar way as the `ccbts_cv/ccbts_cv/objectID_to_position_transform.py` executable. It also uses a callback that controls the vacuum gripper, via the topic `vacuum_pump_center` and publishes the name of the grasped object, if any, in the `grasped_object` topic.
        * `grip_webots_action_server` is an example of how an action server for gripping would be designed, for future reference.
    * launch: Contains the launch files for Webots. `ccbts_webots_moveit` is the one we currently use, which also includes `ccbts_webots_robot_model`.
    * resource: Contains various configuration files used for launching the simulation. `spec.yml` is the yaml file that `spawner.py` uses to spawn objects in the environment.
    * rviz: Contains the files for launching the visualization of the robot and objects via Rviz.
    * worlds: Contains the environment scene, `factory.wbt`.

* **executive_smach**

    `executive_smach` is the state machines package, used for the pick and place tasks.

* **pymoveit2**

    `pymoveit2` is the Python API of the MoveIt package, used for moving the UR.

* **vgc10_driver**

    `vgc10_driver` contains packages for the description of the UR with the VGC10 vacuum gripper and the drivers for the gripper.


## Challenges

The future challenges of the COCOBOTs project, that may need to be addressed are:
* How does the robot knows the position of the user? It must be able to recognise and track the user.
* Introduction of a `confidence` value for the object detection module. The confidence metric can be then used to evaluate the accuracy of a pick and place task. 
    * Is the grasped object, the object that the user really wants? 
    * Did the robotic arm grasped the object from its center position? What if the object’s position is eventually wrong? How does the robot knows?
    * Report if there is no high confidence for an object.





