# 🎯 A→B Controller - Native Ubuntu

**Updated version of the autonomous navigation controller, migrated from WSL2 to native Ubuntu.**

> 📖 **Note:** This is the modern version of the controller. The older WSL2-based version is located at [🧭 Autonomous Navigation](Navegación-Autónoma).

---

## 📋 Differences vs. WSL2 version

| Aspect | WSL2 Version | This Version (Native Ubuntu) |
|---------|--------------|------------------------------|
| Environment | WSL2 with `.wslconfig` | Native Ubuntu 24.04 |
| World | Custom `waypoint_race.sdf` | Official VRX `sydney_regatta.sdf` |
| A/B Points | Physical buoys in the world | Coordinates in the script (`PUNTO_B`) |
| Control | Position only | **True heading (quaternions)** |
| Parser | `gz model -m wamv -p` | `gz topic -e dynamic_pose/info` |
| Frequency | ~2 Hz | **~20 Hz** |
| Validated routes | 1 | **2** |

---

## 🎯 Description

A proportional controller that navigates the WAM-V from its current position (point A) to a specified destination point (point B) without manual intervention.

**Features:**

- Reads the WAM-V pose from Gazebo (`/world/sydney_regatta/dynamic_pose/info`)
- Calculates distance and **heading** (using quaternions)
- Publishes commands to the thrusters with heading correction
- Stops automatically upon arrival (< 3m from destination)

**Location:** `~/vrx_ws/src/vrx/scripts/controlador_ab.py`

---

## 🚀 How to launch it

### Terminal 1: Gazebo + VRX

```bash
cd ~/vrx_ws
source install/setup.bash
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta
```

### Terminal 2: Visualizer v6 (optional)

```bash
source ~/vrx_ws/install/setup.bash
python3 ~/vrx_ws/src/vrx/scripts/visualizar_trayectoria_v6.py
```

### Terminal 3: RViz2 (optional)

```bash
source ~/vrx_ws/install/setup.bash
rviz2
```

### Terminal 4: A→B Controller

```bash
source ~/vrx_ws/install/setup.bash
python3 ~/vrx_ws/src/vrx/scripts/controlador_ab.py
```

### Parameters

| Parameter | Description | Default value |
| -- | -- | -- |
| `PUNTO_B` | Destination coordinates (x, y) | `(-500.0, 200.0)` |
| `DISTANCIA_LLEGADA` | Threshold to consider "arrived" | `3.0 m` |
| `POTENCIA_MAX` | Maximum thruster power | `400` |
| `GANANCIA_ANGULO` | Kp for heading correction | `1.5` |
| `DISTANCIA_FRENADO` | Distance where braking begins | `10.0 m` |

---

## Change the destination

```bash
sed -i 's/PUNTO_B = (-500.0, 200.0)/PUNTO_B = (-480.0, 150.0)/' \
~/vrx_ws/src/vrx/scripts/controlador_ab.py
```

---
---

# 🎯 Controlador A→B - Ubuntu Nativo

**Versión actualizada del controlador de navegación autónoma, migrado de WSL2 a Ubuntu nativo.**

> 📖 **Nota:** Esta es la versión moderna del controlador. La versión antigua basada en WSL2 se encuentra en [🧭 Navegación Autónoma](Navegación-Autónoma).

---

## 📋 Diferencias vs. versión WSL2

| Aspecto | Versión WSL2 | Esta versión (Ubuntu Nativo) |
|---------|--------------|------------------------------|
| Entorno | WSL2 con `.wslconfig` | Ubuntu 24.04 nativo |
| Mundo | `waypoint_race.sdf` personalizado | `sydney_regatta.sdf` oficial de VRX |
| Puntos A/B | Boyas físicas en el mundo | Coordenadas en el script (`PUNTO_B`) |
| Control | Solo posición | **Rumbo real (cuaterniones)** |
| Parser | `gz model -m wamv -p` | `gz topic -e dynamic_pose/info` |
| Frecuencia | ~2 Hz | **~20 Hz** |
| Rutas validadas | 1 | **2** |

---

## 🎯 Descripción

Un controlador proporcional que navega el WAM-V desde su posición actual (punto A) hasta un punto de destino especificado (punto B) sin intervención manual.

**Características:**

- Lee la pose del WAM-V desde Gazebo (`/world/sydney_regatta/dynamic_pose/info`)
- Calcula distancia y **rumbo** (usando cuaterniones)
- Publica comandos a los propulsores con corrección de rumbo
- Se detiene automáticamente al llegar (< 3m del destino)

**Ubicación:** `~/vrx_ws/src/vrx/scripts/controlador_ab.py`

---

## 🚀 Cómo lanzarlo

### Terminal 1: Gazebo + VRX

```bash
cd ~/vrx_ws
source install/setup.bash
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta
```

### Terminal 2: Visualizador v6 (opcional)

```bash
source ~/vrx_ws/install/setup.bash
python3 ~/vrx_ws/src/vrx/scripts/visualizar_trayectoria_v6.py
```

### Terminal 3: RViz2 (opcional)

```bash
source ~/vrx_ws/install/setup.bash
rviz2
```

### Terminal 4: Controlador A→B

```bash
source ~/vrx_ws/install/setup.bash
python3 ~/vrx_ws/src/vrx/scripts/controlador_ab.py
```

### Parámetros

| Parámetro | Descripción | Valor por defecto |
| -- | -- | -- |
| `PUNTO_B` | Coordenadas de destino (x, y) | `(-500.0, 200.0)` |
| `DISTANCIA_LLEGADA` | Umbral para considerar "llegado" | `3.0 m` |
| `POTENCIA_MAX` | Potencia máxima de los propulsores | `400` |
| `GANANCIA_ANGULO` | Kp para corrección de rumbo | `1.5` |
| `DISTANCIA_FRENADO` | Distancia donde comienza el frenado | `10.0 m` |

---

## Cambiar el destino

```bash
sed -i 's/PUNTO_B = (-500.0, 200.0)/PUNTO_B = (-480.0, 150.0)/' \
~/vrx_ws/src/vrx/scripts/controlador_ab.py
```