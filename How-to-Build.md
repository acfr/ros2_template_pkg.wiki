### Prerequisites
- Ubuntu 22.04
- ROS2 Humble
- Docker
- Pre-Commit

### Install ROS2

To install ROS2 follow the official instructions provided here.

Make sure to install the version that corresponds to the branch you require or slight modifications may be required to compile the code.

https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html

### Create a Development Workspace
``` bash
mkdir -p ~/dev_ws/src
```
### Clone a Package
``` bash
cd ~/dev_ws/src
git clone -c http.sslverify=false https://github.com/acfr/ros2_template_pkg.git
cd ros2_template_pkg
git submodule init
pre-commit install
git -c http.sslverify=false submodule update
cd ../..
rosdep install -i --from-path src --rosdistro humble -y
colcon build
```

### Setup your Worksapce
- Install pip
`sudo apt install python3-pip`

- Install Pre-Commit
`pip install pre-commit`

- Install docker using the following instructions
https://docs.docker.com/engine/install/ubuntu/

- By default, Docker is only accessible with root privileges (sudo). If you want to use docker as a regular user, you need to add your user to the docker group.
``` bash
sudo addgroup --system docker
sudo adduser $USER docker
newgrp docker
sudo snap disable docker
sudo snap enable docker
```
