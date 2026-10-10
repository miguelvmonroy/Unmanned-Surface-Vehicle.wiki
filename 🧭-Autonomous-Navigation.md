# 🧭 Autonomous A→B Navigation

<img width="1023" height="552" alt="image" src="https://github.com/user-attachments/assets/3c92cf16-c703-4297-bea5-bced5abb690d" />

> A complete guide to autonomously navigating the WAM-V boat from Point A (red buoy) to Point B (green buoy) using ROS 2, Gazebo, and VRX.

---

## 📋 Introduction

This guide explains how to make the **WAM-V boat navigate automatically** from Point A to Point B in a straight line, using ROS 2, Gazebo, and VRX.

**Objective:** The boat must navigate autonomously from the red buoy (Point A) to the green buoy (Point B), correcting its course as necessary.

---

## 📋 Prerequisites

Before starting, ensure you have the following installed and running:

| Requirement | Status |
| ----------- | ------ |
| Gazebo Harmonic | ✅ |
| ROS 2 Jazzy | ✅ |
| Compiled VRX | ✅ |
| Custom world `waypoint_race.sdf` | ✅ |
| Configuration file `waypoint_race_config.yaml` | ✅ |

> 📖 See also: [Installation](Instalación) · [Boat Control](Control-de-la-Lancha)

---

## Step 1: Create the World with Buoys

### 1.1 Copy the Base World

```bash
cd ~/vrx_ws/src/vrx/vrx_gz/worlds/
cp sydney_regatta.sdf waypoint_race.sdf
```

### 1.2 Add Buoys A and B

Open the `waypoint_race.sdf` file and insert the following before `</world>`:

#### XML File

## Start and Finish Buoys

Two buoys are used in the simulation environment as reference points to define the start and finish of the autonomous surface vehicle (ASV) trajectory.

- **Point A – Red Buoy:** represents the starting point of the trajectory.
- **Point B – Green Buoy:** represents the target point or finish line.
- Both buoys are configured as static objects (`static=true`).

### Gazebo Configuration

```xml
<!-- ============================================ -->
<!-- POINT A - RED BUOY (Start)                   -->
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
<!-- POINT B - GREEN BUOY (Goal)                  -->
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
```

### Parameters

| Parameter | Point A | Point B |
| --------- | ------- | ------- |
| Name | buoy_point_a | buoy_point_b |
| Function | Start | Finish |
| X Position | -5 m | 50 m |
| Y Position | 0 m | 0 m |
| Z Position | 0 m | 0 m |
| Radius | 0.5 m | 0.5 m |
| Height | 1.5 m | 1.5 m |
| Color | Red | Green |
| Static | Yes | Yes |

### Position Interpretation

The tag:

```xml
<pose>-5 0 0 0 0 0</pose>
```

defines the model's position and orientation:

```text
X Y Z Roll Pitch Yaw
```

Therefore:

- **Point A:** `(-5, 0, 0)`
- **Point B:** `(50, 0, 0)`

The longitudinal distance between the two points is **55 m**, given that both are located on the X-axis.

This setup allows the red buoy to be used as the starting point and the green buoy as the target point to evaluate the ASV's path planning and path following.

### 1.3 Rename the World

```bash
sed -i 's/<world name="sydney_regatta">/<world name="waypoint_race">/' waypoint_race.sdf
```

### 1.4 Copy to the Installation Folder

```bash
cp waypoint_race.sdf ~/vrx_ws/install/share/vrx_gz/worlds/
```

---

## Step 2: Configure Initial Position

### 2.1 Create Configuration File

```bash
cat > ~/vrx_ws/src/vrx/vrx_gz/config/waypoint_race_config.yaml << 'EOF'
- model_name: wamv
  model_type:
EOF
```

---

# 🧭 Navegación Autónoma A→B

<img width="1023" height="552" alt="image" src="https://github.com/user-attachments/assets/3c92cf16-c703-4297-bea5-bced5abb690d" />

> Una guía completa para navegar autónomamente el bote WAM-V desde el Punto A (boya roja) hasta el Punto B (boya verde) usando ROS 2, Gazebo y VRX.

---

## 📋 Introducción

Esta guía explica cómo hacer que el **bote WAM-V navegue automáticamente** desde el Punto A hasta el Punto B en línea recta, usando ROS 2, Gazebo y VRX.

**Objetivo:** El bote debe navegar autónomamente desde la boya roja (Punto A) hasta la boya verde (Punto B), corrigiendo su rumbo según sea necesario.

---

## 📋 Requisitos Previos

Antes de comenzar, asegúrate de tener lo siguiente instalado y funcionando:

| Requisito | Estado |
| ----------- | ------ |
| Gazebo Harmonic | ✅ |
| ROS 2 Jazzy | ✅ |
| VRX Compilado | ✅ |
| Mundo personalizado `waypoint_race.sdf` | ✅ |
| Archivo de configuración `waypoint_race_config.yaml` | ✅ |

> 📖 Ver también: [Instalación](Instalación) · [Control de la Lancha](Control-de-la-Lancha)

---

## Paso 1: Crear el Mundo con Boyas

### 1.1 Copiar el Mundo Base

```bash
cd ~/vrx_ws/src/vrx/vrx_gz/worlds/
cp sydney_regatta.sdf waypoint_race.sdf
```

### 1.2 Agregar las Boyas A y B

Abre el archivo `waypoint_race.sdf` e inserta lo siguiente antes de `</world>`:

#### Archivo XML

## Boyas de Inicio y Meta

Se utilizan dos boyas en el entorno de simulación como puntos de referencia para definir el inicio y la meta de la trayectoria del vehículo de superficie autónomo (ASV).

- **Punto A – Boya Roja:** representa el punto de inicio de la trayectoria.
- **Punto B – Boya Verde:** representa el punto objetivo o línea de meta.
- Ambas boyas están configuradas como objetos estáticos (`static=true`).

### Configuración de Gazebo

```xml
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
```

### Parámetros

| Parámetro | Punto A | Punto B |
| --------- | ------- | ------- |
| Nombre | buoy_point_a | buoy_point_b |
| Función | Inicio | Meta |
| Posición X | -5 m | 50 m |
| Posición Y | 0 m | 0 m |
| Posición Z | 0 m | 0 m |
| Radio | 0.5 m | 0.5 m |
| Altura | 1.5 m | 1.5 m |
| Color | Rojo | Verde |
| Estático | Sí | Sí |

### Interpretación de la Posición

La etiqueta:

```xml
<pose>-5 0 0 0 0 0</pose>
```

define la posición y orientación del modelo:

```text
X Y Z Roll Pitch Yaw
```

Por lo tanto:

- **Punto A:** `(-5, 0, 0)`
- **Punto B:** `(50, 0, 0)`

La distancia longitudinal entre los dos puntos es de **55 m**, dado que ambos están ubicados sobre el eje X.

Esta configuración permite utilizar la boya roja como punto de inicio y la boya verde como punto objetivo para evaluar la planificación y seguimiento de trayectoria del ASV.

### 1.3 Renombrar el Mundo

```bash
sed -i 's/<world name="sydney_regatta">/<world name="waypoint_race">/' waypoint_race.sdf
```

### 1.4 Copiar a la Carpeta de Instalación

```bash
cp waypoint_race.sdf ~/vrx_ws/install/share/vrx_gz/worlds/
```

---

## Paso 2: Configurar la Posición Inicial

### 2.1 Crear el Archivo de Configuración

```bash
cat > ~/vrx_ws/src/vrx/vrx_gz/config/waypoint_race_config.yaml << 'EOF'
- model_name: wamv
  model_type:
EOF
```