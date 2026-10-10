# 🔧 Installation Guide

## 📋 System Requirements

- **Operating System:** Windows 11 with WSL2
- **Disk Space:** 20 GB available
- **RAM:** 8 GB minimum (16 GB recommended)
- **Internet Connection:** For downloading packages

---

## 🪟 Step 1: Install WSL2 on Windows

From PowerShell as administrator:

```powershell
# Enable WSL
wsl --install

# Verify installation
wsl --status

# Install Ubuntu 24.04
wsl --install -d Ubuntu-24.04
```

---

## 🪟 Step 2: Update Ubuntu

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 🪟 Step 3: Install Gazebo Harmonic

```bash
# Add repository
sudo curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null

# Install
sudo apt update
sudo apt install gz-harmonic -y

# Configure graphics
echo "export LIBGL_ALWAYS_SOFTWARE=1" >> ~/.bashrc
source ~/.bashrc
```

---

## 🪟 Step 4: Install ROS 2 Jazzy

```bash
# Add repository
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# Install
sudo apt update
sudo apt install ros-jazzy-desktop-full -y

# Configure environment
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 🪟 Step 5: Install VRX

```bash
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
```

---

## ✅ Final Verification

```bash
# See ROS 2
ros2 -h

# See Gazebo
gz sim --help

# See VRX
ros2 pkg list | grep vrx
```

---

# 🔧 Guía de Instalación

## 📋 Requisitos del Sistema

- **Sistema Operativo:** Windows 11 con WSL2
- **Espacio en Disco:** 20 GB disponibles
- **RAM:** 8 GB mínimo (16 GB recomendado)
- **Conexión a Internet:** Para descargar paquetes

---

## 🪟 Paso 1: Instalar WSL2 en Windows

Desde PowerShell como administrador:

```powershell
# Habilitar WSL
wsl --install

# Verificar instalación
wsl --status

# Instalar Ubuntu 24.04
wsl --install -d Ubuntu-24.04
```

---

## 🪟 Paso 2: Actualizar Ubuntu

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 🪟 Paso 3: Instalar Gazebo Harmonic

```bash
# Agregar repositorio
sudo curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null

# Instalar
sudo apt update
sudo apt install gz-harmonic -y

# Configurar gráficos
echo "export LIBGL_ALWAYS_SOFTWARE=1" >> ~/.bashrc
source ~/.bashrc
```

---

## 🪟 Paso 4: Instalar ROS 2 Jazzy

```bash
# Agregar repositorio
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# Instalar
sudo apt update
sudo apt install ros-jazzy-desktop-full -y

# Configurar entorno
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 🪟 Paso 5: Instalar VRX

```bash
# Crear espacio de trabajo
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
```

---

## ✅ Verificación Final

```bash
# Ver ROS 2
ros2 -h

# Ver Gazebo
gz sim --help

# Ver VRX
ros2 pkg list | grep vrx
```