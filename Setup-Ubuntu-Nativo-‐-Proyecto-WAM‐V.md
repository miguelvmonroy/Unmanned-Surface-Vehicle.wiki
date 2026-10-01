## 🎯 Objetivo

Visualizar la trayectoria del **WAM-V** (lancha autónoma) en tiempo real en RViz2,
con una latencia **menor a 20 ms**.

**Resultado obtenido:** ✅ Cumple con **2x de margen** (95 Hz, ~10 ms)

---

## 🖥️ Hardware

| Componente | Especificación |
|-----------|---------------|
| Laptop | ASUS TUF Gaming F15 (FX506HC) |
| CPU | Intel Core i5-11400H |
| RAM | 32 GB |
| GPU | NVIDIA GeForce RTX 3050 Mobile |

## 📦 Distribución de discos

### 1 Partición 

nvme0n1 (512 GB) — Windows 11

├─ p1 (272 MB) EFI Windows

├─ p2 (16 MB) MSR

├─ p3 (510 GB) Windows C: (BitLocker)

├─ p4 (1.2 GB) Recovery

└─ p5 (272 MB) Recovery

###2 Partición 

nvme1n1 (1 TB) — Ubuntu + Respaldo

├─ p1 (512 MB) EFI Ubuntu → /boot/efi

├─ p2 (650 GB) ext4 Xubuntu → /

└─ p3 (280 GB) NTFS Respaldo → /mnt/respaldo



## 🚀 Instalación de software

### ROS 2 Jazzy

Terminal

sudo apt install -y ros-jazzy-desktop ros-dev-tools

echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc


### Gazebo Harmonic 8.15

sudo curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list

sudo apt update && sudo apt install -y gz-harmonic


### VRX (compilado desde source)

mkdir -p ~/vrx_ws/src && cd ~/vrx_ws/src

git clone https://github.com/osrf/vrx.git -b jazzy

cd ~/vrx_ws && rosdep install --from-paths src --ignore-src -r -y

colcon build --merge-install --symlink-install

echo "source ~/vrx_ws/install/setup.bash" >> ~/.bashrc


### 



<!DOCTYPE html>

<html>
<head>
	
	
	<title></title>
	<meta name="generator" content="LibreOffice 24.2.7.2 (Linux)"/>
	<style type="text/css">
		body,div,table,thead,tbody,tfoot,tr,th,td,p { font-family:"Liberation Sans"; font-size:x-small }
		a.comment-indicator:hover + comment { background:#ffd; position:absolute; display:block; border:1px solid black; padding:0.5em;  } 
		a.comment-indicator { background:red; display:inline-block; border:1px solid black; width:0.5em; height:0.5em;  } 
		comment { display:none;  } 
	</style>
	
</head>

<body>

Números finales |   |   |  
-- | -- | -- | --
Métrica | WSL2 (antes) | Ubuntu nativo (ahora) | Objetivo
Frecuencia pose | 5 Hz | 95 Hz | ≥50 Hz
Latencia | ~430 ms | ~10 ms | ≤20 ms
Estado | ❌ | ✅ 2x margen | —


</body>

</html>
