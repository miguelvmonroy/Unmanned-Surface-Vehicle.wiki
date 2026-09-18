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
---
## 🌊 Paso 1: Crear el mundo con boyas

## 1.1 Copiar el mundo base

```
cd ~/vrx_ws/src/vrx/vrx_gz/worlds/
cp sydney_regatta.sdf waypoint_race.sdf
---

---
## 1.2 Agregar las boyas A y B
Insertar antes de </world> en el archivo waypoint_race.sdf:


<!-- ============================================ -->
<!-- PUNTO A - BOYA ROJA (Inicio)                 -->
<!-- ============================================ -->
<model name="buoy_point_a">
  <static>true</static>
  <pose>-5 0 0 0 0 0</pose>
  <link name="link">
    <visual name="visual">
      <geometry>
        <cylinder>
          <radius>0.5</radius>
          <length>1.5</length>
        </cylinder>
      </geometry>
      <material>
        <ambient>1 0 0 1</ambient>
        <diffuse>1 0 0 1</diffuse>
        <specular>0.5 0.5 0.5 1</specular>
      </material>
    </visual>
  </link>
</model>

<!-- ============================================ -->
<!-- PUNTO B - BOYA VERDE (Meta)                  -->
<!-- ============================================ -->
<model name="buoy_point_b">
  <static>true</static>
  <pose>50 0 0 0 0 0</pose>
  <link name="link">
    <visual name="visual">
      <geometry>
        <cylinder>
          <radius>0.5</radius>
          <length>1.5</length>
        </cylinder>
      </geometry>
      <material>
        <ambient>0 1 0 1</ambient>
        <diffuse>0 1 0 1</diffuse>
        <specular>0.5 0.5 0.5 1</specular>
      </material>
    </visual>
  </link>
</model>
---
---
## 1.3 Renombrar el mundo
sed -i 's/<world name="sydney_regatta">/<world name="waypoint_race">/' waypoint_race.sdf
---
---
## 1.4 Copiar a la carpeta instalada
cp waypoint_race.sdf ~/vrx_ws/install/share/vrx_gz/worlds/
---
---
## 🎯 Paso 2: Configurar posición inicial de la lancha
## 2.1 Crear archivo de configuración

cat > ~/vrx_ws/src/vrx/vrx_gz/config/waypoint_race_config.yaml << 'EOF'
- model_name: wamv
  model_type: wam-v
  position:
    xyz: [-10, 0, 0.5]
    rpy: [0, 0, 0]
EOF
---





