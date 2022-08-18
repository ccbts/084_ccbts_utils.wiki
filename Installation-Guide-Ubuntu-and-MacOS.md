A ROS2 Foxy (docker) setup with all the required dependencies for this project (and it will be updated on the go), coupled with Webots simulator R2022a in a Ubuntu 20.04 environment. The setup may work with or without GPU (follow the corresponding guidelines). 

### Prerequisites

These tools will be installed in step 3. Ignore it if they are already installed:

* [docker](https://docs.docker.com/engine/install/ubuntu/) (and make sure is running)
* [docker-compose](https://docs.docker.com/compose/install/)
* [docker-nvidia2](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) if on a **GPU-accelerated system**
* Xserver
    * For Ubuntu: `xhost +local:*` or `xhost +local:docker` (for docker) on Terminal
    * For Mac: e.g. [XQuartz](https://www.xquartz.org/). To install and configure it, follow this [tutorial](https://affolter.net/running-a-docker-container-with-gui-on-mac-os/)
  
### Set Up Docker containing ROS2 & Webots
After completing this section, you are able to run ROS2 and Webots in a docker container.

1. Open a terminal, create a folder in which you will save the dockerfiles, e.g. `cocobots`.
```
cd ~
mkdir cocobots
chown -R $USER:$USER /home/$USER/cocobots
cd cocobots
```

2. Git clone [this repository](https://github.com/ccbts/084_ccbts_utils) in the root of your workspace folder (cocobots):
```
git clone https://github.com/ccbts/084_ccbts_utils.git
```

3. Install the dependencies (skip this step if the dependencies have already been installed)
* For Ubuntu with GPU:
  ```
  chmod +x ./084_ccbts_utils/webots_ros2/setup_project_ubuntu_gpu.sh;
  sudo bash ./084_ccbts_utils/webots_ros2/setup_project_ubuntu_gpu.sh
  ```
* For Ubuntu without GPU:
  ```
  chmod +x ./084_ccbts_utils/webots_ros2/setup_project_ubuntu_nogpu.sh
  sudo bash ./084_ccbts_utils/webots_ros2/setup_project_ubuntu_nogpu.sh
  ```
* For Mac:
  ```
  chmod +x ./084_ccbts_utils/webots_ros2/setup_project_mac.sh;
  /bin/bash ./084_ccbts_utils/webots_ros2/setup_project_mac.sh
  ```

4. Add the user to the sudo group:
```
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
```

5. Build the docker:
* With GPU:
  ```
  docker-compose -f 084_ccbts_utils/webots_ros2/compose-ubuntu.yaml build
  ```
* Without GPU:
  ```
  docker-compose -f 084_ccbts_utils/webots_ros2/compose-ubuntu-nogpu.yaml build
  ```

6. Start the XServer:
* For Ubuntu: `xhost +local:*` or `xhost +local:docker` (for docker) on Terminal
* For Mac: e.g. [XQuartz](https://www.xquartz.org/). To install and configure it, follow this [tutorial](https://affolter.net/running-a-docker-container-with-gui-on-mac-os/). 

7. Run the docker (May need `sudo`):
* With GPU:
  ```
  docker run --gpus=all -it -e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix:rw -p 50001-50003:50001-50003 -p 29999:29999 --net=host --device-cgroup-rule='c 189:* rmw' ros2_webots
  ```
* Without GPU:
  ```
  docker run --rm -it --user=root -e DISPLAY -e TERM   -e QT_X11_NO_MITSHM=1  -v /tmp/.X11-unix:/tmp/.X11-unix   -v /etc/localtime:/etc/localtime:ro  -p 50001-50003:50001-50003 -p 29999:29999 --net=host --device-cgroup-rule='c 189:* rmw' ros2_webots
  ```

### Set Up the Cocobots Environment, the UR Driver & MoveIt Inside the Docker

After completing this section, you are able to launch the webots simulation and manipulate the Universal Robot arm from ROS2 in the docker container.

1. By now, you already set up and can interact with ROS2 and Webots in docker. If you also want to clone the cocobots repositories, then follow the rest of the instructions inside the container. Remember to source everytime you open a new terminal. First we have to [create a new ssh code](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) to clone the repositories of the project:

```
ssh-keygen -t ed25519 -C ""
eval "$(ssh-agent -s)"
ssh-add /root/.ssh/id_ed25519
cat /root/.ssh/id_ed25519.pub
# Then select and copy the contents of the id_ed25519.pub file displayed in the terminal to your clipboard
# Go to your account in Github > Settings > SSH and GPG keys > New SSH key > Add a title (eg Docker) 
# > Paste in the "Key field" > Add SSH key > Type your password if prompted
ssh-keygen -F github.com || ssh-keyscan github.com >>/root/.ssh/known_hosts
```

2. Install the required dependencies (OAK D Lite and UR drivers and Cocobots specific repos):
```
./cocobots_ws/install_dependencies.sh 
```

3. Replace `{{SERVER_IP_REPLACE}}` of the file `ur_driver_ws/src/Universal_Robots_ROS2_Driver/ur_robot_driver/resources/ros_control.urscript`, with your host IP. If you don't know the host IP, check it with:
```
ifconfig
```

4. Build the new packages and source the environment:
```
cd ~/ur_driver_ws
colcon build
source install/setup.bash
cd ../cocobots_ws;
source install/setup.bash
```

5. Make sure your laptop and the robot is connected to the same network. 

6. To launch the simulation, see [here](https://github.com/ccbts/084_ccbts_utils/wiki/Using-Webots-Environment).

Take a look at [Getting Started with the Real UR](https://github.com/ccbts/084_ccbts_utils/wiki/Getting-Started-with-the-Real-UR) to start manipulating the UR from ROS2.
