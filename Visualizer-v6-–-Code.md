# WAM-V Trajectory Visualizer

> **Note:** The English version below is a full translation of the Spanish content. The original text was in Spanish; this document presents both languages side by side for clarity.

---

## 🇬🇧 English

# WAM-V Trajectory Visualizer

## 📄 Description

Python script that:

1. Reads `/world/sydney_regatta/dynamic_pose/info` from Gazebo using `gz topic -e`
2. Parses the WAM-V position using regex
3. Publishes a `LINE_STRIP` Marker to `/trayectoria_wamv`
4. RViz2 renders it in real-time

**Location:** `~/vrx_ws/src/vrx/scripts/visualizar_trayectoria_v6.py`

---

## 🚀 How to Launch

### Terminal 1: Gazebo + VRX

```bash
cd ~/vrx_ws
source install/setup.bash
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta
```

### Terminal 2: Visualizer v6

```bash
source ~/vrx_ws/install/setup.bash
python3 ~/vrx_ws/src/vrx/scripts/visualizar_trayectoria_v6.py
```

### Terminal 3: RViz2

```bash
source ~/vrx_ws/install/setup.bash
rviz2
```

### Terminals 4 & 5: Thrusters (to move the WAM-V)

#### Terminal 4

```bash
ros2 topic pub -r 20 /wamv/thrusters/left/thrust std_msgs/msg/Float64 "data: 300.0"
```

#### Terminal 5

```bash
ros2 topic pub -r 20 /wamv/thrusters/right/thrust std_msgs/msg/Float64 "data: 300.0"
```

---

## 🎯 RViz2 Configuration (first time)

- **Fixed Frame:** `wamv/wamv/base_link`
- **Add → By topic →** `/trayectoria_wamv` **→** `Marker`
- **Target Frame:** `wamv/wamv/base_link`
- **Distance:** 30
- **Focal Point:** X=0, Y=0, Z=0

---

## 🛑 How to Stop All

In each terminal, press `Ctrl+C`.

Or in a new terminal:

```bash
pkill -9 -f "gz sim"
pkill -9 -f "ros2 launch"
pkill -9 -f "parameter_bridge"
pkill -9 -f "visualizar_trayectoria"
pkill -9 -f "rviz2"
pkill -9 -f "ros2 topic pub"
```

---

## 🎯 Thrusters: How to Move the WAM-V

| Left | Right | Movement       |
| ---- | ----- | -------------- |
| 300  | 300   | Straight ahead |
| 500  | 200   | Turn right     |
| 200  | 500   | Turn left      |
| -300 | -300  | Reverse        |
| 300  | -300  | Spin in place  |

---

## 📊 Verify It's Working

### Pose frequency

```bash
timeout 10 ros2 topic hz /wamv/pose
```

> Expected: ~95 Hz

### Visualizer frequency

```bash
timeout 10 ros2 topic hz /trayectoria_wamv
```

> Expected: ~20 Hz

### View the points in the visualizer

Check the v6 terminal:

```
Point 50  | (-532.05, 162.03)
Point 100 | (-531.59, 162.74)
```

---

## 🇪🇸 Español

# Visualizador de Trayectoria del WAM-V

## 📄 Descripción

Script de Python que:

1. Lee `/world/sydney_regatta/dynamic_pose/info` desde Gazebo usando `gz topic -e`
2. Parsea la posición del WAM-V usando regex
3. Publica un Marker `LINE_STRIP` en `/trayectoria_wamv`
4. RViz2 lo renderiza en tiempo real

**Ubicación:** `~/vrx_ws/src/vrx/scripts/visualizar_trayectoria_v6.py`

---

## 🚀 Cómo Lanzar

### Terminal 1: Gazebo + VRX

```bash
cd ~/vrx_ws
source install/setup.bash
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta
```

### Terminal 2: Visualizador v6

```bash
source ~/vrx_ws/install/setup.bash
python3 ~/vrx_ws/src/vrx/scripts/visualizar_trayectoria_v6.py
```

### Terminal 3: RViz2

```bash
source ~/vrx_ws/install/setup.bash
rviz2
```

### Terminales 4 y 5: Thrusters (para mover el WAM-V)

#### Terminal 4

```bash
ros2 topic pub -r 20 /wamv/thrusters/left/thrust std_msgs/msg/Float64 "data: 300.0"
```

#### Terminal 5

```bash
ros2 topic pub -r 20 /wamv/thrusters/right/thrust std_msgs/msg/Float64 "data: 300.0"
```

---

## 🎯 Configuración de RViz2 (primera vez)

- **Fixed Frame:** `wamv/wamv/base_link`
- **Add → By topic →** `/trayectoria_wamv` **→** `Marker`
- **Target Frame:** `wamv/wamv/base_link`
- **Distance:** 30
- **Focal Point:** X=0, Y=0, Z=0

---

## 🛑 Cómo Detener Todo

En cada terminal, presiona `Ctrl+C`.

O en una nueva terminal:

```bash
pkill -9 -f "gz sim"
pkill -9 -f "ros2 launch"
pkill -9 -f "parameter_bridge"
pkill -9 -f "visualizar_trayectoria"
pkill -9 -f "rviz2"
pkill -9 -f "ros2 topic pub"
```

---

## 🎯 Thrusters: Cómo Mover el WAM-V

| Izquierda | Derecha | Movimiento        |
| --------- | ------- | ----------------- |
| 300       | 300     | Recto hacia adelante |
| 500       | 200     | Girar a la derecha |
| 200       | 500     | Girar a la izquierda |
| -300      | -300    | Reversa           |
| 300       | -300    | Girar en el lugar |

---

## 📊 Verificar que Funciona

### Frecuencia de pose

```bash
timeout 10 ros2 topic hz /wamv/pose
```

> Esperado: ~95 Hz

### Frecuencia del visualizador

```bash
timeout 10 ros2 topic hz /trayectoria_wamv
```

> Esperado: ~20 Hz

### Ver los puntos en el visualizador

Revisa la terminal v6:

```
Point 50  | (-532.05, 162.03)
Point 100 | (-531.59, 162.74)
```

---

## 📌 Notes / Notas

- The English section is a full translation of the original Spanish content.
- La sección en inglés es una traducción completa del contenido original en español.
- Both sections follow the same structure and hierarchy for easy comparison.
- Ambas secciones siguen la misma estructura y jerarquía para facilitar la comparación.