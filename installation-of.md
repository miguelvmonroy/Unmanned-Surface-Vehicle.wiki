# 🔧 Installation Guide

## 📋 System Requirements

- **Operating System:** Windows 11 with WSL2
- **Disk Space:** 20 GB available
- **RAM:** 8 GB minimum (16 GB recommended)
- **Internet Connection:** For downloading packages

---

## 🪟 Step 1: Install WSL2 on Windows

### From PowerShell as administrator:


# Enable WSL
wsl --install

# Verify installation
wsl --status

# Install Ubuntu 24.04
wsl --install -d Ubuntu-24.04

## 🪟 Step 2: Update Ubuntu
sudo apt update && sudo apt upgrade -y

## 🪟 Step 3: Install Gazebo Harmonic
# Add repository
sudo curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg]

http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null

# Install
sudo apt update
sudo apt install gz-harmonic -y

# Configure graphics
echo "export LIBGL_ALWAYS_SOFTWARE=1" >> ~/.bashrc
source ~/.bashrc

# Add repository
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# Install
sudo apt update
sudo apt install ros-jazzy-desktop-full -y

# Configure environment
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
# Add repository
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# Install
sudo apt update
sudo apt install ros-jazzy-desktop-full -y

# Configure environment
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc

## 🪟 Step 4: Install ROS 2 Jazzy

# Add repository
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# Install
sudo apt update
sudo apt install ros-jazzy-desktop-full -y

# Configure environment
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc


## 🪟 Step 5: Install VRX

# Create workspace
mkdir -p ~/vrx_ws/src
cd ~/vrx_ws/src
git clone https://github.com/osrf/vrx.git
cd vrx
git checkout main

# Install dependencies
cd ~/vrx_ws
sudo apt install python3-rosdep python3-colcon-common-extensions -y
sudo rosdep init
rosdep update
rosdep install --from-paths src --ignore-src -r -y

# Compile
colcon build --merge-install

# Configure environment
echo "source ~/vrx_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc

## Final Verification


# See ROS 2
ros2 -h

# See Gazebo
gz sim --help

# See VRX
ros2 pkg list | grep vrx