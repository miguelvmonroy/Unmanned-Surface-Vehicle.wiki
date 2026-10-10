# 🧭 Autonomous A→B Navigation

<img width="1023" height="552" alt="image" src="https://github.com/user-attachments/assets/3c92cf16-c703-4297-bea5-bced5abb690d" />

> A complete guide to autonomously navigating the WAM-V boat from Point A (red buoy) to Point B (green buoy) using ROS 2, Gazebo, and VRX.

## 📋 Introduction

This guide explains how to make the **WAM-V boat navigate automatically** from Point A to Point B in a straight line, using ROS 2, Gazebo, and VRX.

**Objective:** The boat must navigate autonomously from the red buoy (Point A) to the green buoy (Point B), correcting its course as necessary.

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

# Start and Finish Buoys

Two buoys are used in the simulation environment as reference points to define the start and finish of the autonomous surface vehicle (ASV) trajectory.

- **Point A – Red Buoy:** represents the starting point of the trajectory.
- **Point B – Green Buoy:** represents the target point or finish line.
- Both buoys are configured as static objects (`static=true`).

## Gazebo Configuration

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

## Parameters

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
```