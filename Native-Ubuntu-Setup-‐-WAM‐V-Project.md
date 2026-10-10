# 🎯 Objective / Objetivo

## 🇬🇧 English

Visualize the trajectory of the **WAM-V** (autonomous boat) in real-time in RViz2, with a latency of **less than 20 ms**.

**Result achieved:** ✅ Meets the target with a **2x margin** (95 Hz, ~10 ms)

---

## 🖥️ Hardware

| Component | Specification                     |
| --------- | --------------------------------- |
| Laptop    | ASUS TUF Gaming F15 (FX506HC)     |
| CPU       | Intel Core i5-11400H              |
| RAM       | 32 GB                             |
| GPU       | NVIDIA GeForce RTX 3050 Mobile    |

---

## 📦 Disk Distribution

### 1st Partition

`nvme0n1` (512 GB) — Windows 11

- `p1` (272 MB) — EFI Windows
- `p2` (16 MB) — MSR
- `p3` (510 GB) — Windows C: (BitLocker)
- `p4` (1.2 GB) — Recovery
- `p5` (272 MB) — Recovery

### 2nd Partition

`nvme1n1` (1 TB) — Ubuntu + Backup

- `p1` (512 MB) — EFI Ubuntu → `/boot/efi`
- `p2` (650 GB) — ext4 Xubuntu → `/`
- `p3` (280 GB) — NTFS Backup → `/mnt/backup`

---

## 🚀 Software Installation

### ROS 2 Jazzy

```bash
sudo apt install -y ros-jazzy-desktop ros-dev-tools
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
```

### Gazebo Harmonic 8.15

```bash
sudo curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list
sudo apt update && sudo apt install -y gz-harmonic
```

### VRX (compiled from source)

```bash
mkdir -p ~/vrx_ws/src && cd ~/vrx_ws/src
git clone https://github.com/osrf/vrx.git -b jazzy
cd ~/vrx_ws && rosdep install --from-paths src --ignore-src -r -y
colcon build --merge-install --symlink-install
echo "source ~/vrx_ws/install/setup.bash" >> ~/.bashrc
```

---

## 📈 Final Figures

| Metric          | WSL2 (before) | Native Ubuntu (now) | Target   |
| --------------- | ------------- | ------------------- | -------- |
| Pose frequency  | 5 Hz          | 95 Hz               | ≥ 50 Hz  |
| Latency         | ~430 ms       | ~10 ms              | ≤ 20 ms  |
| Status          | ❌            | ✅ 2x margin        | —        |

---

## 🐛 Resolved Issues

1. WSL2 with high latency → Migrate to native Ubuntu
2. Xubuntu installer crashes → Use `debootstrap` (CLI)
3. BitLocker blocks access → Suspend BitLocker first
4. Empty `fstab` caused read-only mode → Write using UUIDs
5. `/wamv/pose` returns sensor data, not world pose → Use `/world/sydney_regatta/dynamic_pose/info`
6. RViz2 discards the Marker → `frame_id = "wamv/wamv/base_link"`

---

## 🇪🇸 Español

Visualiza la trayectoria del **WAM-V** (embarcación autónoma) en tiempo real en RViz2, con una latencia de **menos de 20 ms**.

**Resultado obtenido:** ✅ Cumple el objetivo con un **margen de 2x** (95 Hz, ~10 ms)

---

## 🖥️ Hardware

| Componente | Especificación                     |
| ---------- | ---------------------------------- |
| Portátil   | ASUS TUF Gaming F15 (FX506HC)      |
| CPU        | Intel Core i5-11400H               |
| RAM        | 32 GB                              |
| GPU        | NVIDIA GeForce RTX 3050 Mobile     |

---

## 📦 Distribución de Discos

### 1ª Partición

`nvme0n1` (512 GB) — Windows 11

- `p1` (272 MB) — EFI Windows
- `p2` (16 MB) — MSR
- `p3` (510 GB) — Windows C: (BitLocker)
- `p4` (1.2 GB) — Recovery
- `p5` (272 MB) — Recovery

### 2ª Partición

`nvme1n1` (1 TB) — Ubuntu + Backup

- `p1` (512 MB) — EFI Ubuntu → `/boot/efi`
- `p2` (650 GB) — ext4 Xubuntu → `/`
- `p3` (280 GB) — NTFS Backup → `/mnt/backup`

---

## 🚀 Instalación de Software

### ROS 2 Jazzy

```bash
sudo apt install -y ros-jazzy-desktop ros-dev-tools
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
```

### Gazebo Harmonic 8.15

```bash
sudo curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list
sudo apt update && sudo apt install -y gz-harmonic
```

### VRX (compilado desde fuente)

```bash
mkdir -p ~/vrx_ws/src && cd ~/vrx_ws/src
git clone https://github.com/osrf/vrx.git -b jazzy
cd ~/vrx_ws && rosdep install --from-paths src --ignore-src -r -y
colcon build --merge-install --symlink-install
echo "source ~/vrx_ws/install/setup.bash" >> ~/.bashrc
```

---

## 📈 Cifras Finales

| Métrica           | WSL2 (antes) | Ubuntu Nativo (ahora) | Objetivo |
| ----------------- | ------------ | --------------------- | -------- |
| Frecuencia de pose | 5 Hz         | 95 Hz                 | ≥ 50 Hz  |
| Latencia          | ~430 ms      | ~10 ms                | ≤ 20 ms  |
| Estado            | ❌           | ✅ margen 2x          | —        |

---

## 🐛 Problemas Resueltos

1. WSL2 con alta latencia → Migrar a Ubuntu nativo
2. El instalador de Xubuntu falla → Usar `debootstrap` (CLI)
3. BitLocker bloquea el acceso → Suspender BitLocker primero
4. `fstab` vacío causó modo de solo lectura → Escribir usando UUIDs
5. `/wamv/pose` devuelve datos del sensor, no la pose mundial → Usar `/world/sydney_regatta/dynamic_pose/info`
6. RViz2 descarta el Marker → `frame_id = "wamv/wamv/base_link"`