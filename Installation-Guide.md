# Installation Guide

## System Requirements

It is highly recommended to run Webots on a supported [GPU](https://www.cyberbotics.com/doc/guide/system-requirements). It can also work without a graphics card, however, it is not recommended.
For a GPU system, make sure you have, or update to the latest GPU drives from [here](https://www.nvidia.com/download/index.aspx), and that your system has at least **OpenGL 3.3**.

The following operating systems are supported:
* **Linux** (preferred)
* Mac (it doesn't work on some Macs due to limited support of OpenGL)
* It was not tested on Windows

## Installation Steps

Through this installation guide a ROS2 Foxy setup with all the required dependencies for this project, coupled with Webots simulator R2022a in an Ubuntu 20.04 environment, will be installed in a container. 

Follow [**I.**](https://github.com/ccbts/084_ccbts_utils/wiki/Installation-Guide#set-up-docker-containing-ros2--webots) to setup ROS2 and Webots on your system.

Subsequently follow [**II.**](https://github.com/ccbts/084_ccbts_utils/wiki/Installation-Guide#set-up-the-cocobots-environment-the-ur-driver--moveit-inside-the-docker) to setup the COCOBOTs environment in ROS2 and Webots.


### Prerequisites

Install the following dependencies for your system:

* `git`, `make` and `docker`
* [docker-nvidia2](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) if on an **Nvidia GPU-accelerated system**
* Xserver
    * For Ubuntu: `xhost +local:*` or `xhost +local:docker` (for docker) on Terminal
    * For Mac: e.g. [XQuartz](https://www.xquartz.org/). To install and configure it, follow this [tutorial](https://affolter.net/running-a-docker-container-with-gui-on-mac-os/)
  

### **I.** Set Up Docker containing ROS2 & Webots
After completing this section, you are able to run ROS2 and Webots in a docker container.

1) Run docker daemon and add yourself to docker group
    ```sh
    sudo systemctl enable docker.service
    sudo systemctl start docker.service
    sudo usermod -aG docker $USER
    ```

1) Start the XServer:
   * For Ubuntu: `xhost +local:*` or `xhost +local:docker` (for docker) on Terminal
   * For Mac: e.g. [XQuartz](https://www.xquartz.org/). To install and configure it, follow this [tutorial](https://affolter.net/running-a-docker-container-with-gui-on-mac-os/). 

1) Create a new workspace `cocobots_ws` and source `cocobots_ws/src` directory
    ```sh
    mkdir -p ~/cocobots_ws/src
    ```
1)  Clone this repository to `cocobots_ws/src/ccbts`
    ```sh
    git clone https://github.com/ccbts/084_ccbts_utils.git ~/cocobots_ws/src/ccbts/docker
    ```
1) Run provisioning script 
   ```sh
   cd ~/cocobots_ws/src/ccbts/docker
   make devel
   ```
1) Wait for the provisioning script to finish
1) Acces the environment from any terminal window
    ```sh
    docker exec -it ccbts-devel bash
    ```
    Graphical applications started inside this terminal will use your existing Xorg session to display.



### **II.** Set Up the COCOBOTS Environment, the UR Driver & MoveIt Inside the Docker

By now, you already set up and can interact with ROS2 and Webots in docker. After completing this section, you are able to launch the COCOBOTS simulation and manipulate the Universal Robot arm from ROS2 in the docker container.

Remember to source everytime you open a new terminal.

1) Make sure to have your [SSH keys added to GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

1) Install the required dependencies (OAK D Lite and UR drivers and COCOBOTS specific repos):
    ```
    ~/.setup/install_dependencies.sh 
    ```
1) Follow the [Usage Guidelines](https://github.com/ccbts/084_ccbts_utils/wiki/Usage) to launch the real robot or the simulation.
