## 📄 Descripción

Script Python que:
1. Lee `/world/sydney_regatta/dynamic_pose/info` de Gazebo usando `gz topic -e`
2. Parsea la posición del WAM-V con regex
3. Publica un Marker `LINE_STRIP` en `/trayectoria_wamv`
4. RViz2 lo dibuja en tiempo real

**Ubicación:** `~/vrx_ws/src/vrx/scripts/visualizar_trayectoria_v6.py`



## 🚀 Cómo lanzarlo

### Terminal 1: Gazebo + VRX
cd ~/vrx_ws

source install/setup.bash

ros2 launch vrx_gz competition.launch.py world:=sydney_regatta

### Terminal 2: Visualizador v6

source ~/vrx_ws/install/setup.bash

python3 ~/vrx_ws/src/vrx/scripts/visualizar_trayectoria_v6.py


### Terminal 3: RViz2
source ~/vrx_ws/install/setup.bash

rviz2