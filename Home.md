# 🚤 Lancha Autónoma — Wiki Resumida

> **ES:** Wiki del proyecto **Lancha Autónoma** (USV — Unmanned Surface Vehicle).
>
> **EN:** Wiki of the **Autonomous Boat** (USV — Unmanned Surface Vehicle) project.

---

## 🎯 Objetivo / Objective

**ES:** Desarrollar una lancha autónoma para navegación en entornos acuáticos, implementando sistemas de control y navegación autónoma, validando algoritmos en simulación (VRX) y desplegando en hardware real.

**EN:** Develop an autonomous boat for navigation in aquatic environments, implementing control and autonomous navigation systems, validating algorithms in simulation (VRX), and deploying to real hardware.

---

## 🛠️ Tecnologías / Technologies

| Tecnología | Versión | Propósito |
|---|---|---|
| ROS 2 | Jazzy | Framework de robótica |
| Gazebo | Harmonic | Simulador 3D |
| VRX | Última | Simulador USV |
| Python | 3.12 | Scripts de control |
| C++ | 17 | Nodos ROS 2 |

---

## 📊 Estado del Proyecto / Project Status

| Módulo | Estado | Progreso |
|---|---|---|
| Simulación VRX | ✅ | 100% |
| Control Manual | ✅ | 100% |
| Monitoreo de Sensores | ✅ | 100% |
| Navegación Autónoma | 🔄 | 40% |
| Pruebas de Hardware | ⏳ | 0% |

---

## 🖥️ Hardware

| Componente | Especificación |
|---|---|
| Portátil | ASUS TUF Gaming F15 (FX506HC) |
| CPU | Intel Core i5-11400H |
| RAM | 32 GB |
| GPU | NVIDIA GeForce RTX 3050 Mobile |

**Distribución de discos:**

- `nvme0n1` (512 GB) — Windows 11
- `nvme1n1` (1 TB) — Ubuntu + Backup

---

## 🔧 Instalación / Installation

### Requisitos

- Windows 11 con WSL2 (o Ubuntu nativo)
- 20 GB de disco disponible
- 8 GB RAM mínimo (16 GB recomendado)

### Pasos principales

1. **WSL2 + Ubuntu 24.04**

```powershell
wsl --install -d Ubuntu-24.04

## Gazebo Harmonic

sudo apt install gz-harmonic -y



## ROS 2 Jazzy

sudo apt install ros-jazzy-desktop-full -y

echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc

