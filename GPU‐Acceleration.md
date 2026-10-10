# 🚀 GPU Acceleration in WSL2 for Gazebo and RViz2

## 📋 Introduction

This guide explains how to enable **GPU acceleration** in WSL2 for Gazebo Harmonic and RViz2, migrating from software rendering (`llvmpipe`) to D3D12 hardware acceleration using an NVIDIA GPU.

**Goal:** Improve marine simulation FPS from ~10 FPS to ~60+ FPS.

**Requirements:**

- Windows 11 (22H2 or higher)
- WSL2 with Ubuntu 24.04
- NVIDIA GPU (RTX 3050 or higher)
- NVIDIA Driver 570+ on Windows

---

## 🔍 Step 1: Check current GPU status

### 1.1 Check `/dev/dxg` (WSL GPU device)

```bash
ls -la /dev/dxg
```

### Expected output:

```
crw-rw-rw- 1 root root 10, 258 ... /dev/dxg
```

✅ If it exists → WSL has access to the GPU.

### 1.2 Check the current renderer

```bash
sudo apt install mesa-utils pciutils -y
glxinfo -B
```

Expected output (with GPU disabled):

```
OpenGL renderer string: llvmpipe (LLVM 20.1.2, 256 bits)
Accelerated: no
```

❌ If it says llvmpipe → Software rendering (CPU).

### 1.3 Check the GPU with nvidia-smi

```bash
nvidia-smi
```

Expected output:

```
NVIDIA GeForce RTX 3050 ...   On
46C  P0  XXW / 75W  - XX MiB / 4096MiB
```

✅ If it works → The NVIDIA driver is exposed to WSL.

### 1.4 Verify D3D12 libraries

```bash
ls -la /usr/lib/wsl/lib/libd3d12*
```

Expected output:

```
-r-xr-xr-x ... libd3d12.so
-r-xr-xr-x ... libd3d12core.so
```

✅ If they exist → The libraries are present.

## 🎮 Step 2: Install/Update NVIDIA Driver on Windows

⚠️ **IMPORTANT:** The driver is installed on Windows, not on Ubuntu. Download the latest driver from: https://www.nvidia.com/Download/index.aspx

- Minimum version: 570 or higher
- Install the driver on Windows
- Restart Windows
- Verify after restarting:

```bash
nvidia-smi
```

## ⚙️ Step 3: Configure `~/.bashrc`

### 3.1 Backup

```bash
cp ~/.bashrc ~/.bashrc.backup
```

### 3.2 Remove old configuration

```bash
# Remove LIBGL_ALWAYS_SOFTWARE (forced software rendering)
sed -i '/LIBGL_ALWAYS_SOFTWARE/d' ~/.bashrc

# Remove ROS setup duplicates
sed -i '/source \/opt\/ros\/jazzy\/setup.bash/d' ~/.bashrc
sed -i '/source ~\/vrx_ws\/install\/setup.bash/d' ~/.bashrc
```

### 3.3 Add GPU configuration

```bash
cat >> ~/.bashrc << 'EOF'

# NVIDIA GPU for WSL2 (D3D12)
export GALLIUM_DRIVER=d3d12
export MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA
export LIBGL_ALWAYS_SOFTWARE=0
export LD_LIBRARY_PATH=/usr/lib/wsl/lib:$LD_LIBRARY_PATH

# ROS 2 Jazzy + VRX
source /opt/ros/jazzy/setup.bash
source ~/vrx_ws/install/setup.bash

EOF
```

### 3.4 Apply changes

```bash
source ~/.bashrc
```

## ✅ Step 4: Verify the GPU

### 4.1 View environment variables

```bash
echo "GALLIUM_DRIVER=$GALLIUM_DRIVER"
echo "MESA_D3D12_DEFAULT_ADAPTER_NAME=$MESA_D3D12_DEFAULT_ADAPTER_NAME"
echo "LIBGL_ALWAYS_SOFTWARE=$LIBGL_ALWAYS_SOFTWARE"
```

Expected Terminal output:

```
GALLIUM_DRIVER=d3d12
MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA
LIBGL_ALWAYS_SOFTWARE=0
```

### 4.2 Verify the renderer

```bash
glxinfo -B | grep -E "renderer|Accelerated|Device"
```

Expected output:

```
Device: D3D12 (NVIDIA GeForce RTX 3050 Laptop GPU)
Accelerated: yes
OpenGL renderer string: D3D12 (NVIDIA GeForce RTX 3050 Laptop GPU)
```

✅ If it says D3D12 (NVIDIA...) → GPU enabled!

## 🎮 Step 5: Test Gazebo with GPU

### 5.1 Close any running simulations

```bash
pkill -f "gz sim"
pkill -f "ros2"
```

### 5.2 Test standalone Gazebo

```bash
gz sim shapes.sdf
```

Observe:

- ✅ Opens faster
- ✅ High FPS (bottom right corner)
- ✅ Smooth rendering

### 5.3 Verify real-time GPU usage

In another terminal:

```bash
watch -n 1 nvidia-smi
```

Expected output:

```
| 0  NVIDIA GeForce RTX 3050 ...   | XX%  |
| Processes:                        | |
| 0   XXXX  G   /ruby              | ← gz sim
```

✅ If GPU-Util > 0% and gz sim appears → GPU is in use!

## 🚤 Step 6: Test VRX with GPU

### 6.1 Launch VRX simulation

```bash
cd ~/vrx_ws
source install/setup.bash
ros2 launch vrx_gz competition.launch.py \
world:=waypoint_race \
config_file:=$HOME/vrx_ws/src/vrx/vrx_gz/config/waypoint_race_config.yaml \
sim_mode:=sim
```

### 6.2 Monitor GPU

```bash
watch -n 1 nvidia-smi
```

Expected output:

```
GPU-Util: 30-60%
Memory Usage: 300-800 MiB
```

---

# 🚀 Aceleración por GPU en WSL2 para Gazebo y RViz2

## 📋 Introducción

Esta guía explica cómo habilitar la **aceleración por GPU** en WSL2 para Gazebo Harmonic y RViz2, migrando del renderizado por software (`llvmpipe`) a la aceleración por hardware D3D12 usando una GPU NVIDIA.

**Objetivo:** Mejorar los FPS de la simulación marina de ~10 FPS a ~60+ FPS.

**Requisitos:**

- Windows 11 (22H2 o superior)
- WSL2 con Ubuntu 24.04
- GPU NVIDIA (RTX 3050 o superior)
- Driver NVIDIA 570+ en Windows

---

## 🔍 Paso 1: Verificar el estado actual de la GPU

### 1.1 Verificar `/dev/dxg` (dispositivo GPU de WSL)

```bash
ls -la /dev/dxg
```

### Salida esperada:

```
crw-rw-rw- 1 root root 10, 258 ... /dev/dxg
```

✅ Si existe → WSL tiene acceso a la GPU.

### 1.2 Verificar el renderizador actual

```bash
sudo apt install mesa-utils pciutils -y
glxinfo -B
```

Salida esperada (con GPU deshabilitada):

```
OpenGL renderer string: llvmpipe (LLVM 20.1.2, 256 bits)
Accelerated: no
```

❌ Si dice llvmpipe → Renderizado por software (CPU).

### 1.3 Verificar la GPU con nvidia-smi

```bash
nvidia-smi
```

Salida esperada:

```
NVIDIA GeForce RTX 3050 ...   On
46C  P0  XXW / 75W  - XX MiB / 4096MiB
```

✅ Si funciona → El driver NVIDIA está expuesto a WSL.

### 1.4 Verificar las librerías D3D12

```bash
ls -la /usr/lib/wsl/lib/libd3d12*
```

Salida esperada:

```
-r-xr-xr-x ... libd3d12.so
-r-xr-xr-x ... libd3d12core.so
```

✅ Si existen → Las librerías están presentes.

## 🎮 Paso 2: Instalar/Actualizar el Driver NVIDIA en Windows

⚠️ **IMPORTANTE:** El driver se instala en Windows, no en Ubuntu. Descarga el driver más reciente desde: https://www.nvidia.com/Download/index.aspx

- Versión mínima: 570 o superior
- Instala el driver en Windows
- Reinicia Windows
- Verifica después de reiniciar:

```bash
nvidia-smi
```

## ⚙️ Paso 3: Configurar `~/.bashrc`

### 3.1 Respaldo

```bash
cp ~/.bashrc ~/.bashrc.backup
```

### 3.2 Eliminar configuración antigua

```bash
# Eliminar LIBGL_ALWAYS_SOFTWARE (renderizado por software forzado)
sed -i '/LIBGL_ALWAYS_SOFTWARE/d' ~/.bashrc

# Eliminar duplicados de configuración de ROS
sed -i '/source \/opt\/ros\/jazzy\/setup.bash/d' ~/.bashrc
sed -i '/source ~\/vrx_ws\/install\/setup.bash/d' ~/.bashrc
```

### 3.3 Agregar configuración de GPU

```bash
cat >> ~/.bashrc << 'EOF'

# GPU NVIDIA para WSL2 (D3D12)
export GALLIUM_DRIVER=d3d12
export MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA
export LIBGL_ALWAYS_SOFTWARE=0
export LD_LIBRARY_PATH=/usr/lib/wsl/lib:$LD_LIBRARY_PATH

# ROS 2 Jazzy + VRX
source /opt/ros/jazzy/setup.bash
source ~/vrx_ws/install/setup.bash

EOF
```

### 3.4 Aplicar cambios

```bash
source ~/.bashrc
```

## ✅ Paso 4: Verificar la GPU

### 4.1 Ver variables de entorno

```bash
echo "GALLIUM_DRIVER=$GALLIUM_DRIVER"
echo "MESA_D3D12_DEFAULT_ADAPTER_NAME=$MESA_D3D12_DEFAULT_ADAPTER_NAME"
echo "LIBGL_ALWAYS_SOFTWARE=$LIBGL_ALWAYS_SOFTWARE"
```

Salida esperada en terminal:

```
GALLIUM_DRIVER=d3d12
MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA
LIBGL_ALWAYS_SOFTWARE=0
```

### 4.2 Verificar el renderizador

```bash
glxinfo -B | grep -E "renderer|Accelerated|Device"
```

Salida esperada:

```
Device: D3D12 (NVIDIA GeForce RTX 3050 Laptop GPU)
Accelerated: yes
OpenGL renderer string: D3D12 (NVIDIA GeForce RTX 3050 Laptop GPU)
```

✅ Si dice D3D12 (NVIDIA...) → ¡GPU habilitada!

## 🎮 Paso 5: Probar Gazebo con GPU

### 5.1 Cerrar cualquier simulación en ejecución

```bash
pkill -f "gz sim"
pkill -f "ros2"
```

### 5.2 Probar Gazebo de forma independiente

```bash
gz sim shapes.sdf
```

Observa:

- ✅ Abre más rápido
- ✅ FPS altos (esquina inferior derecha)
- ✅ Renderizado fluido

### 5.3 Verificar el uso de GPU en tiempo real

En otra terminal:

```bash
watch -n 1 nvidia-smi
```

Salida esperada:

```
| 0  NVIDIA GeForce RTX 3050 ...   | XX%  |
| Processes:                        | |
| 0   XXXX  G   /ruby              | ← gz sim
```

✅ Si GPU-Util > 0% y aparece gz sim → ¡La GPU está en uso!

## 🚤 Paso 6: Probar VRX con GPU

### 6.1 Lanzar la simulación VRX

```bash
cd ~/vrx_ws
source install/setup.bash
ros2 launch vrx_gz competition.launch.py \
world:=waypoint_race \
config_file:=$HOME/vrx_ws/src/vrx/vrx_gz/config/waypoint_race_config.yaml \
sim_mode:=sim
```

### 6.2 Monitorear la GPU

```bash
watch -n 1 nvidia-smi
```

Salida esperada:

```
GPU-Util: 30-60%
Memory Usage: 300-800 MiB
```