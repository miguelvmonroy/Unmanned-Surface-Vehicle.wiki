# 🎯 Controlador A→B - Ubuntu Nativo

**Versión actualizada del controlador de navegación autónoma, migrado de WSL2 a Ubuntu nativo.**

> 📖 **Nota:** Esta es la versión moderna del controlador. La versión antigua basada en WSL2 está en [🧭 Navegación Autónoma](Navegación-Autónoma).

---

## 📋 Diferencias vs versión WSL2

| Aspecto | Versión WSL2 | Esta versión (Ubuntu Nativo) |
|---------|--------------|------------------------------|
| Entorno | WSL2 con `.wslconfig` | Ubuntu 24.04 nativo |
| Mundo | `waypoint_race.sdf` personalizado | `sydney_regatta.sdf` oficial VRX |
| Puntos A/B | Boyas físicas en el mundo | Coordenadas en el script (`PUNTO_B`) |
| Control | Solo posición | **Heading real (cuaterniones)** |
| Parser | `gz model -m wamv -p` | `gz topic -e dynamic_pose/info` |
| Frecuencia | ~2 Hz | **~20 Hz** |
| Rutas validadas | 1 | **2** |

---

## 🎯 Descripción

Controlador proporcional que lleva el WAM-V desde su posición actual (punto A) hasta un punto destino (punto B) especificado, sin intervención manual.

**Características:**
- Lee la pose del WAM-V desde Gazebo (`/world/sydney_regatta/dynamic_pose/info`)
- Calcula distancia y **rumbo** (con cuaterniones)
- Publica comandos a los thrusters con corrección de rumbo
- Se detiene automáticamente al llegar (< 3m del destino)

**Ubicación:** `~/vrx_ws/src/vrx/scripts/controlador_ab.py`

---

## 🚀 Cómo lanzarlo

### Terminal 1: Gazebo + VRX
```bash
cd ~/vrx_ws
source install/setup.bash
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta



### Terminal 2: Visualizador v6 (opcional)

source ~/vrx_ws/install/setup.bash
python3 ~/vrx_ws/src/vrx/scripts/visualizar_trayectoria_v6.py

### Terminal 3: RViz2 (opcional)

source ~/vrx_ws/install/setup.bash
rviz2

### Terminal 4: Controlador A→B

source ~/vrx_ws/install/setup.bash
python3 ~/vrx_ws/src/vrx/scripts/controlador_ab.py




