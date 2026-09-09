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


<html>
<body>
<!--StartFragment--><h2 style="font: 700 22px / 32px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; margin: 32px 0px 16px; color: rgb(15, 17, 21); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="">⚠️ Solución de Problemas</span></h2><div class="ds-scroll-area ds-scroll-area--show-on-focus-within ds-scroll-area--enabled _1210dd7 c03cafe9" style="--dsl-scroll-area-gutters-disappear-delay: 1s; z-index: 0; position: relative; overflow: auto; scrollbar-width: none; color: rgb(15, 17, 21); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; --container-height: 184px;"><div class="ds-scroll-area__gutters" style="--dsl-scroll-area-scrollbar-bg: #e5e5e5; --dsl-scroll-area-scrollbar-hover: #d4d4d4; pointer-events: none; z-index: 1000; transition: opacity 0.1s ease-out; opacity: 1; display: block; --container-height: 184px; position: sticky; top: 0px; left: 0px; right: 0px; width: 752px; height: 0px;"><div class="ds-scroll-area__horizontal-gutter" style="position: absolute; left: 0px; right: 0px; display: block; top: 170px; height: 8px;"></div><div class="ds-scroll-area__vertical-gutter" style="position: absolute; right: 3px; top: 3px; bottom: -181px; width: 8px;"></div></div>
Problema | Solución
-- | --
Gazebo no abre | export LIBGL_ALWAYS_SOFTWARE=1
colcon no encontrado | sudo apt install python3-colcon-common-extensions
rosdep no encontrado | sudo apt install python3-rosdep

</div><!--EndFragment-->
</body>
</html>
