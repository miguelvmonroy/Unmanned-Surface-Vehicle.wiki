# 🚀 Aceleración por GPU en WSL2 para Gazebo y RViz2

## 📋 Introducción

Esta guía explica cómo habilitar la **aceleración por GPU** en WSL2 para Gazebo Harmonic y RViz2, migrando de renderizado por software (`llvmpipe`) a aceleración por hardware D3D12 con una GPU NVIDIA.

**Objetivo:** Mejorar los FPS en la simulación marina de ~10 FPS a ~60+ FPS.

**Requisitos:**
- Windows 11 (22H2 o superior)
- WSL2 con Ubuntu 24.04
- GPU NVIDIA (RTX 3050 o superior)
- Driver NVIDIA 570+ en Windows

---

## 🔍 Paso 1: Verificar el estado actual de la GPU

### 1.1 Verificar `/dev/dxg` (WSL GPU device)

bash
ls -la /dev/dxg


###Salida esperada:
crw-rw-rw- 1 root root 10, 258 ... /dev/dxg


✅ Si existe → WSL tiene acceso a la GPU.


## 1.2 Verificar el renderizador actual
sudo apt install mesa-utils pciutils -y
glxinfo -B

Salida esperada (con GPU deshabilitada):

OpenGL renderer string: llvmpipe (LLVM 20.1.2, 256 bits)
Accelerated: no

❌ Si dice llvmpipe → Renderizado por software (CPU).

## 1.3 Verificar la GPU con nvidia-smi

bash
nvidia-smi

Salida esperada:
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/migue/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/migue/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


NVIDIA GeForce RTX 3050 ...     On
--
46C    P0  XXW / 75W  \| XX MiB / 4096MiB



</body>

</html>


✅ Si funciona → El driver NVIDIA está expuesto a WSL.


## 1.4 Verificar librerías D3D12

bash
ls -la /usr/lib/wsl/lib/libd3d12*

Salida esperada:

-r-xr-xr-x ... libd3d12.so
-r-xr-xr-x ... libd3d12core.so

✅ Si existen → Las librerías están presentes.

## 🎮 Paso 2: Instalar/Actualizar Driver NVIDIA en Windows
⚠️ IMPORTANTE: El driver se instala en Windows, no en Ubuntu.

Descarga el driver más reciente desde: https://www.nvidia.com/Download/index.aspx

Versión mínima: 570 o superior

Instala el driver en Windows

Reinicia Windows

Verificar después del reinicio:

bash
nvidia-smi


## ⚙️ Paso 3: Configurar ~/.bashrc
## 3.1 Backup
bash
cp ~/.bashrc ~/.bashrc.backup

## 3.2 Eliminar configuración antigua
bash
# Eliminar LIBGL_ALWAYS_SOFTWARE (forzaba renderizado por software)
sed -i '/LIBGL_ALWAYS_SOFTWARE/d' ~/.bashrc

# Eliminar duplicados de ROS setup
sed -i '/source \/opt\/ros\/jazzy\/setup.bash/d' ~/.bashrc
sed -i '/source ~\/vrx_ws\/install\/setup.bash/d' ~/.bashrc

## 3.3 Agregar configuración de GPU

bash
cat >> ~/.bashrc << 'EOF'

# ============================================
# GPU NVIDIA para WSL2 (D3D12)
# ============================================
export GALLIUM_DRIVER=d3d12
export MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA
export LIBGL_ALWAYS_SOFTWARE=0
export LD_LIBRARY_PATH=/usr/lib/wsl/lib:$LD_LIBRARY_PATH

# ============================================
# ROS 2 Jazzy + VRX
# ============================================
source /opt/ros/jazzy/setup.bash
source ~/vrx_ws/install/setup.bash
EOF

## 3.4 Aplicar cambios

bash
source ~/.bashrc

## ✅ Paso 4: Verificar la GPU
## 4.1 Ver variables de entorno

bash
echo "GALLIUM_DRIVER=$GALLIUM_DRIVER"
echo "MESA_D3D12_DEFAULT_ADAPTER_NAME=$MESA_D3D12_DEFAULT_ADAPTER_NAME"
echo "LIBGL_ALWAYS_SOFTWARE=$LIBGL_ALWAYS_SOFTWARE"

Salida esperada en Terminal:


GALLIUM_DRIVER=d3d12
MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA
LIBGL_ALWAYS_SOFTWARE=0

## 4.2 Verificar el renderizador
bash
glxinfo -B | grep -E "renderer|Accelerated|Device"

Salida esperada:

Device: D3D12 (NVIDIA GeForce RTX 3050 Laptop GPU)
Accelerated: yes
OpenGL renderer string: D3D12 (NVIDIA GeForce RTX 3050 Laptop GPU)
✅ Si dice D3D12 (NVIDIA...) → ¡GPU habilitada!

## 🎮 Paso 5: Probar Gazebo con GPU
## 5.1 Cerrar cualquier simulación

bash
pkill -f "gz sim"
pkill -f "ros2"


## 5.2 Probar Gazebo puro

bash
gz sim shapes.sdf


Observa:

✅ Abre más rápido
✅ FPS altos (esquina inferior derecha)
✅ Renderizado suave

## 5.3 Verificar uso de GPU en tiempo real
En otra terminal:

bash
watch -n 1 nvidia-smi

Salida esperada:

|  0  NVIDIA GeForce RTX 3050 ...   |  XX%  |
| Processes:                        |       |
|  0   XXXX  G   /ruby              |  ← gz sim


✅ Si GPU-Util > 0% y gz sim aparece → ¡GPU en uso!



## 🚤 Paso 6: Probar VRX con GPU
## 6.1 Lanzar simulación VRX

bash
cd ~/vrx_ws
source install/setup.bash
ros2 launch vrx_gz competition.launch.py \
  world:=waypoint_race \
  config_file:=$HOME/vrx_ws/src/vrx/vrx_gz/config/waypoint_race_config.yaml \
  sim_mode:=sim

## 6.2 Monitorear GPU

bash
watch -n 1 nvidia-smi

Salida esperada:

text
GPU-Util: 30-60%
Memory-Usage: 300-800 MiB















