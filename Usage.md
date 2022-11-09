# Usage

There are three ways to use and control the Universal Robot (UR) setup:
    * Real UR
    * Fake-Hardware UR
    * Webots Simulation

The setup for each of the options is similar. They all demonstrate a pick and place state machine of custom-made objects. 

## [Real UR](https://github.com/ccbts/084_ccbts_utils/wiki/Real-UR)

This option launches the visualization and control of a real UR, that is connected to the system's network. The final goal of the real-world demonstration, is to use a computer vision module for object recognition, and use the pick and place state machines for manipulating the recognized objects. To run the real robot, follow [these guidelines](https://github.com/ccbts/084_ccbts_utils/wiki/Real-UR).

## [Fake-Hardware UR](https://github.com/ccbts/084_ccbts_utils/wiki/Fake-Hardware-UR)

This option launches the visualization and control of a UR with fake hardware, i.e. the system is not connected to any real robot, but to simulated (fake) robot's features. To run the fake-hardware UR, [follow these guidelines](https://github.com/ccbts/084_ccbts_utils/wiki/Fake-Hardware-UR).

## [Webots Simulation](https://github.com/ccbts/084_ccbts_utils/wiki/Webots-Simulation)

Webots Simulation spawns a UR robot in an industrial environment, with two boards on either side. On one side, the source board, consists of the objects to be picked by the UR, and place them on the other side, on the target board. To run the Webots Simulation, [follow these guidelines](https://github.com/ccbts/084_ccbts_utils/wiki/Webots-Simulation).

