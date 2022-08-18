A ROS2 Foxy setup with all the required dependencies for this project (and it will be updated on the go), coupled with Webots simulator R2022a in a WSL environment. The setup may work with or without GPU (follow the corresponding guidelines). 

### Prerequisites

The nvidia-docker2 for WSL currently does not support OpenGL applications like Webots, thus, it cannot be installed through a docker. For that reason, that bash script of step 3 will be used instead, or ignore that step if already these tools are installed:

* [ROS2 Foxy](https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html)
* [Webots](https://cyberbotics.com/doc/guide/installation-procedure#installation-on-windows). Webots cannot run as GPU accelerated in WSL, so it is recommended to install Webots natively in Windows, following the official installation instructions, and then create a symlink (shortcut) to the executable file, as is described in the steps under **Set Up Webots**.
* Xserver running, eg [VcXsrvs](https://sourceforge.net/projects/vcxsrv/). To configure it, follow this [tutorial](https://techcommunity.microsoft.com/t5/windows-dev-appconsult/running-wsl-gui-apps-on-windows-10/ba-p/1493242). 
* WSL2 with Ubuntu 20.04 installed

### Set Up ROS2 & Webots
After completing this section, you are able to run ROS2 on WSL.

1. Open a terminal, create a folder `cocobots_ws` as your workspace: 

```
cd ~
mkdir -p cocobots_ws/src
chown -R $USER:$USER /home/$USER/cocobots_ws
```
2. Git clone [this repository](https://github.com/ccbts/084_ccbts_utils) in the root of your workspace folder (`cocobots_ws`):
```
cd ~/cocobots_ws 
git clone https://github.com/ccbts/084_ccbts_utils.git
```
3. Install the dependencies (skip this step if the dependencies have already been installed):
```
chmod +x ./084_ccbts_utils/webots_ros2/setup_project_wsl.sh;
sudo bash ./084_ccbts_utils/webots_ros2/setup_project_wsl.sh
```
4. Build the packages and source the workspace (source every time when you open a new terminal):
```
cd ~/cocobots_ws 
colcon build
source install/setup.bash
```
### Set Up Webots
After completing this section, you are able to run Webots on WSL.

1. Install Webots from the [official site](https://cyberbotics.com/doc/guide/installation-procedure#installation-on-windows) **natively on Windows**.

2. Open a WSL terminal and create a symlink (shortcut) of the Webots executable in a WSL directory, here will be `/usr/local/bin/webots`:
```
sudo ln -s /mnt/c/Program\ Files/Webots/msys64/mingw64/bin/webotsw.exe /usr/local/bin/webots
```
If Webots is installed in another directory other than Program Files, then change accordingly the above command. Also, you can create the symlink in another directory, but then make sure to include that directory in the PATH variable.

3. Configure the Xserver following this [tutorial](https://techcommunity.microsoft.com/t5/windows-dev-appconsult/running-wsl-gui-apps-on-windows-10/ba-p/1493242) (First option: VcXsrv Windows X Server). To avoid having to export the DISPLAY every time that WSL is launched, you can include the command at the end of the /etc/bash.bashrc file:
```
echo "export DISPLAY="`grep nameserver /etc/resolv.conf | sed 's/nameserver //'`:0" >> /home/$USER/.bashrc
```
If webots still don't open even after the installation, then run 
```
echo "export DISPLAY=$(grep nameserver /etc/resolv.conf | awk '{print $2}'):0.0" >> /home/$USER/.bashrc
```

### Set Up Cocobots Environment, the UR Driver & MoveIt 
After completing this section, you are able to launch the webots simulation and/or manipulate the Universal Robot arm from ROS2 on WSL.

1. By now, you already set up and can interact with ROS2 and Webots. If you also want to clone the cocobots repositories, then follow the rest of the instructions inside the container. First we have to [create a new ssh code](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) to clone the repositories of the project:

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



