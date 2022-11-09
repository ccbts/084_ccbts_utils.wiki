# Webots Objects Spawner

Every time a simulation is launched, the `ccbts_webots/worlds/factory.wbt` Webots environment is being set up, consisting of a UR3e on an empty Desk, in an industrial environment.

Once the simulation is launched, the objects for pick and place are spawned once, via the `generate_nodes()` method of `ccbts_webots/spawner.py`.
The `spawner` was based on [this repository](https://gitlab.laas.fr/aniti-robotics/cocopil-simu/-/tree/main/webots/controllers/factory).
This method, intends to read the yaml file at `ccbts_webots/resource/spec.yml` and add nodes in the Webots world environment. Thus, no advanced knowledge of how to create a custom Webots world (.wbt) is needed.

For the COCOBOTs case, the objects refer to a source and a target board, with various tools of different colors, placed on the source board.

It is possible though, to add other objects in the simulation, by editing the `spec.yml` file. For this, the following arguments have to be edited:
* _name: (Optional) For defining the name of the node, in case it is to be used later (DEF Webots function)
* _type: Refers to the type of the node. The type can be a Webots standard (Node, Transform, Table, Desk, UR3e etc), or a custom proto node (eg Board, SocketHead_Screw, Round_Washer etc). The custom proto nodes, are located in the `protos/` folder of the Webots project.
* _number: Defines the number of the nodes to be spawned.

Furthermore, more arguments that are node-specific can be declared. For example node-specific arguments are:
* scale: Scale of the node
* children: To define the children nodes of the node
* translation: The position of the node
* rotation: The rotation of the node
...

More information about Webots Nodes and their arguments, can be found [here](https://cyberbotics.com/doc/reference/nodes-and-api-functions)

The `spec.yml` file is a 5-levels node tree. It has the following form:

- **Main Tree**: GENERATED_TRANSFORM
    - **Main Board groups**: SOURCE_BOARD_TRANSFORM, TARGET_BOARD_TRANSFORM. Each of the source and target board groups, consists of 4 atomic 4-hole boards.
        - **Atomic Board**: Board. This level corresponds to the center of each atomic board. Each of the atomic boards consist of objects.
            - **Objects**: SocketHead_Screw, Triang_Screw, Phillips_Screw, Hex_Screw, Round_Washer, Rect_Washer, Oct_Nut, Hex_Nut, Plate.

![spec.yml](img/spec.yml.png)


The [_Transform_](https://cyberbotics.com/doc/reference/transform) node refers to the coordinate system transformation node. For example, the `SOURCE_BOARD_TRANSFORM` Transform node, refers to the coordinate system under which all the atomic boards of the source board group are placed. The boards, are placed relatively to that coordinate system. Then the following transform node in the next tree level, correspond to the coordinate system of the center of each of the four atomic boards of which the source board consists of. Then the final level corresponds to the coordinate system of each object, relatively to the center of each board.

For adding a new object, simply add a `Transform` node under the desired node tree level, and then add the object below its `children` argument. 

All the Webots objects can be found [here](https://www.cyberbotics.com/doc/guide/objects). We used the [UR3e proto file](https://github.com/cyberbotics/webots/blob/released/projects/robots/universal_robots/protos/UR3e.proto).

For creating new, custom-made objects, follow [this tutorial](https://github.com/ccbts/084_ccbts_utils/wiki/Create-New-Objects).