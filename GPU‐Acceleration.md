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




