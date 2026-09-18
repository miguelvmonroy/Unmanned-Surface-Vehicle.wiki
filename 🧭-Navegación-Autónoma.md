# 🧭 Navegación Autónoma

## 📋 Introducción

Esta guía explica cómo hacer que la lancha **WAM-V navegue automáticamente** del Punto A al Punto B en línea recta, usando ROS 2, Gazebo y VRX.

**Objetivo:** La lancha debe navegar de forma autónoma desde la boya roja (Punto A) hasta la boya verde (Punto B), corrigiendo su rumbo según sea necesario.

---

## 🎯 Requisitos previos

Antes de empezar, asegúrate de tener:

- ✅ Gazebo Harmonic instalado
- ✅ ROS 2 Jazzy instalado
- ✅ VRX compilado
- ✅ Mundo personalizado `waypoint_race.sdf` con las boyas A y B
- ✅ Archivo de configuración `waypoint_race_config.yaml`

> 📖 Ver: [Instalación](Instalación) y [Control de la Lancha](Control-de-la-Lancha)

---

## 🌊 Paso 1: Crear el mundo con boyas

### 1.1 Copiar el mundo base

```bash
cd ~/vrx_ws/src/vrx/vrx_gz/worlds/
cp sydney_regatta.sdf waypoint_race.sdf