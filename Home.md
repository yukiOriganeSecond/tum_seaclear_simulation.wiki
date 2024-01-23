# Magnet Control by Jetson GPIO
January 15, 2024. Yuki Origane

## 1. Setup of Jetson
In this document, Ubuntu 20.04 LTS is considered to be installed to Jetson AGX Orin.
### 1.1. Install ROS2
Basically, we follows the [official web page](https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html). Please see details in the web page.

First, run the command in the terminal.
```bash=
sudo apt install software-properties-common
sudo add-apt-repository universe

sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```
Then, do the update and upgrade.
```bash=
sudo apt update
sudo apt upgrade
```
We are ready to install ROS2 foxy to the Jetson.
```bash=
sudo apt install ros-foxy-desktop python3-argcomplete
sudo apt install ros-dev-tools
```


Here, we setup the environment by loading ```setup.bash```
```bash=
source /opt/ros/foxy/setup.bash
```
Then, please make the workspace.
In ROS2, we use ```colcon```.
```bash=
mkdir -p ~/colcon_ws/src
cd colcon_ws/
```

Try to compile by using ```colcon```
```bash=
colcon build --cmake-clean-cache
```
If you succes, you are ready to use ROS2!

If you get error such that ```colcon``` is not installed, please install ```colcon``` by 
```bash=
sudo apt update
sudo apt install python3-colcon-common-extensions
```

### 1.2. Install JetsonGPIO
To drive Jetson's GPIO's, we need some libraries.
Officialy, NVIDIA provide a library [jetson-gpio](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjbzZOP-t-DAxUazAIHHcicDD4QFnoECBAQAQ&url=https%3A%2F%2Fgithub.com%2FNVIDIA%2Fjetson-gpio&usg=AOvVaw3jyDXgIcitLkxw4JjRLXDB&opi=89978449). But this is only for Python!!

So we install an unofficial library [JetsonGPIO](https://github.com/pjueon/JetsonGPIO) to use C++.
But the process is very easy.

Please clone the repository in your workspace. Then, you can compile by ```colcon```.
```bash=
cd ~colcon_ws/src
git clone https://github.com/pjueon/JetsonGPIO.git
cd ~colcon_ws/
colcon build
```

### 1.3. Copy magnet_controller
Please copy ```magnet_controller```to your workspace.

Then, please compile by ```colcon```.

```bash=
cd ~colcon_ws/
colcon build
```

## 2. Circuit Connection
By using some jumper wire, please connect Jetson GPIO's and magnet controller board.

- Board's IN1+ <---> Jetson's pin16 (GPIO8)
- Board's IN1- <---> Jetson's pin14 (GND)

If you need, please refer the Jetson's [pin map](https://jetsonhacks.com/nvidia-jetson-agx-orin-gpio-header-pinout/).

Then, supply 24V power to magnet controller board.

## 3. Control Magnet from ROS2

Please open a termianal and run some codes.
```bash=
cd ~colcon_ws
source /opt/ros/foxy/setup.bash
source install/setup.bash
ros2 run magnet_controller controller
```

Then, some message like bellow will be emarging on your terminal.
```bash!
[INFO] [1705339469.457417607] [magnet_controller]: Receive topic: 'OFF', Feedback result: 'ON'
```

After that, please open another terminal and run commands.
```bash=
cd ~colcon_ws
source /opt/ros/foxy/setup.bash
source install/setup.bash
```

Please check that PC, smartphone and any other electronic device are NOT near the magnet.
If you check it, please send a command
```bash
ros2 topic pub /magnet_enable std_msgs/msg/String "{data: 'ON'}"
```
Then the magnet will get magnetic force.
Simultaneously, magnet_controller node say as 
```
[INFO] [1705339469.457417607] [magnet_controller]: Receive topic: 'ON', Feedback result: 'ON'
```
If you want to stop magnet, change the message of topic.
```bash
ros2 topic pub /magnet_enable std_msgs/msg/String "{data: 'OFF'}"
```
Then, magnetic force will disappear (or get weak).

Now, magnet controller say that ```Feedback result: `ON` ```. 
But this message **does NOT make sense**. This issue is to be modified in future.
Jetson do not receive any feedback from the board.

## 4. Troubleshooting
### 4.1. ament_error
You would see the ament_error like this at colcon build.
```bash!
itr@itr-jetsonAgx:~/colcon_ws$ colcon build --packages-select magnet_controller
Starting >>> magnet_controller
--- stderr: magnet_controller                         
Traceback (most recent call last):
  File "/opt/ros/foxy/share/ament_cmake_core/cmake/package_templates/templates_2_cmake.py", line 21, in <module>
    from ament_package.templates import get_environment_hook_template_path
ModuleNotFoundError: No module named 'ament_package'
CMake Error at /opt/ros/foxy/share/ament_cmake_core/cmake/ament_cmake_package_templates-extras.cmake:41 (message):
  execute_process(/usr/bin/python3
  /opt/ros/foxy/share/ament_cmake_core/cmake/package_templates/templates_2_cmake.py
  /home/itr/colcon_ws/src/build/magnet_controller/ament_cmake_package_templates/templates.cmake)
  returned error code 1
Call Stack (most recent call first):
  /opt/ros/foxy/share/ament_cmake_core/cmake/ament_cmake_coreConfig.cmake:41 (include)
  /opt/ros/foxy/share/ament_cmake/cmake/ament_cmake_export_dependencies-extras.cmake:15 (find_package)
  /opt/ros/foxy/share/ament_cmake/cmake/ament_cmakeConfig.cmake:41 (include)
  CMakeLists.txt:17 (find_package)


---
Failed   <<< magnet_controller [1.84s, exited with code 1]

Summary: 0 packages finished [4.48s]
  1 package failed: magnet_controller
  1 package had stderr output: magnet_controller
```

This seems to be permission error.
So please add permission to your terminal and try to compile.
```bash=
sudo -s
colcon build
```

### 4.2. Code change is not reflected

First, check that you did ```colcon build``` at the ```~colcon_ws``` not other plase such as ```~colcon_ws/src```.

Then, delete tempolary files and try again.
```bash=
cd ~colcon_ws
sudo rm -r build/ install/ log/
colcon build
```

Also check that you load setup.bash before running magnet_controller.
```bash=
cd ~colcon_ws
source /opt/ros/foxy/setup.bash
source install/setup.bash
```
