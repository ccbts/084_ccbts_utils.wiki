A ROS2 Foxy (docker) setup with all the required dependencies for this project (and it will be updated on the go), coupled with Webots simulator R2022a in an Ubuntu 20.04 environment. The setup may work with or without GPU (follow the corresponding guidelines). 

Follow [**I.**](https://github.com/ccbts/084_ccbts_utils/wiki/Installation-Guide-Ubuntu-and-MacOS#set-up-docker-containing-ros2--webots) to setup ROS2 and Webots on your system.

Subsequently follow [**II.**](https://github.com/ccbts/084_ccbts_utils/wiki/Installation-Guide-Ubuntu-and-MacOS#set-up-the-cocobots-environment-the-ur-driver--moveit-inside-the-docker) to setup the COCOBOTs environment in ROS2 and Webots.


### Prerequisites

Install the following dependencies for your system:

* `git`, `make` and [docker](https://docs.docker.com/engine/install/ubuntu/)
* [docker-compose](https://docs.docker.com/compose/install/)
* [docker-nvidia2](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) if on a **GPU-accelerated system**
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
1) To use the real UR replace `{{SERVER_IP_REPLACE}}` of the file `ur_driver_ws/src/Universal_Robots_ROS2_Driver/ur_robot_driver/resources/ros_control.urscript`, with your host IP. If you don't know the host IP, check it with:
    ```
    ifconfig
    ```

1) Make sure your laptop and the UR is connected to the same network. 

1) To launch the Webots simulation, see [here](https://github.com/ccbts/084_ccbts_utils/wiki/Using-Webots-Environment).

Take a look at [Getting Started with the Real UR](https://github.com/ccbts/084_ccbts_utils/wiki/Getting-Started-with-the-Real-UR) to start manipulating the real UR from ROS2.
