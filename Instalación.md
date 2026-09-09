# 🔧 Guía de Instalación

## 📋 Requisitos del Sistema

- **Sistema Operativo:** Windows 11 con WSL2
- **Espacio en disco:** 20 GB disponibles
- **Memoria RAM:** 8 GB mínimo (16 GB recomendado)
- **Conexión a internet:** Para descarga de paquetes

---

## 🪟 Paso 1: Instalar WSL2 en Windows

### Desde PowerShell como administrador:

```powershell
# Habilitar WSL
wsl --install

# Verificar instalación
wsl --status

# Instalar Ubuntu 24.04
wsl --install -d Ubuntu-24.04

## 🪟 Paso 2: Actualizar Ubuntu
sudo apt update && sudo apt upgrade -y

## 🪟 Paso 3: Instalar Gazebo Harmonic
# Agregar repositorio
sudo curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null

# Instalar
sudo apt update
sudo apt install gz-harmonic -y

# Configurar gráficos
echo "export LIBGL_ALWAYS_SOFTWARE=1" >> ~/.bashrc
source ~/.bashrc

# Agregar repositorio
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# Instalar
sudo apt update
sudo apt install ros-jazzy-desktop-full -y

# Configurar entorno
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
# Agregar repositorio
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# Instalar
sudo apt update
sudo apt install ros-jazzy-desktop-full -y

# Configurar entorno
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc

## 🪟 Paso 4: Instalar ROS 2 Jazzy

# Agregar repositorio
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# Instalar
sudo apt update
sudo apt install ros-jazzy-desktop-full -y

# Configurar entorno
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc


## 🪟 Paso 5: Instalar VRX

# Crear workspace
mkdir -p ~/vrx_ws/src
cd ~/vrx_ws/src
git clone https://github.com/osrf/vrx.git
cd vrx
git checkout main

# Instalar dependencias
cd ~/vrx_ws
sudo apt install python3-rosdep python3-colcon-common-extensions -y
sudo rosdep init
rosdep update
rosdep install --from-paths src --ignore-src -r -y

# Compilar
colcon build --merge-install

# Configurar entorno
echo "source ~/vrx_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc

##  Verificación Final


# Ver ROS 2
ros2 -h

# Ver Gazebo
gz sim --help

# Ver VRX
ros2 pkg list | grep vrx

