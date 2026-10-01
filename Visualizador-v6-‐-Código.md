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


### Terminal 4 y 5: Thrusters (para mover el WAM-V)
#### Terminal 4
ros2 topic pub -r 20 /wamv/thrusters/left/thrust std_msgs/msg/Float64 "data: 300.0"

#### Terminal 5
ros2 topic pub -r 20 /wamv/thrusters/right/thrust std_msgs/msg/Float64 "data: 300.0"


### 🎯 Configuración de RViz2 (primera vez)

Fixed Frame: wamv/wamv/base_link

Add → By topic → /trayectoria_wamv → Marker

Target Frame: wamv/wamv/base_link

Distance: 30

Focal Point: X=0, Y=0, Z=0



### 🛑 Cómo detener todo

En cada terminal, pulsa Ctrl+C.

O en una terminal nueva:

pkill -9 -f "gz sim"

pkill -9 -f "ros2 launch"

pkill -9 -f "parameter_bridge"

pkill -9 -f "visualizar_trayectoria"

pkill -9 -f "rviz2"

pkill -9 -f "ros2 topic pub"

### 🎯 Thrusters: cómo mover el WAM-V

<!DOCTYPE html>

<html>
<head>
</head>

<body>

Izquierdo | Derecho | Movimiento |  
-- | -- | -- | --
300 | 300 | Adelante recto |  
500 | 200 | Gira a la derecha |  
200 | 500 | Gira a la izquierda |  
-300 | -300 | Atrás |  
300 | -300 | Gira sobre su eje |  


</body>

</html>


###  📊 Verificar que funciona
Frecuencia de la pose

timeout 10 ros2 topic hz /wamv/pose

// Esperado: ~95 Hz



###  Frecuencia del visualizador

timeout 10 ros2 topic hz /trayectoria_wamv

// Esperado: ~20 Hz

###   Ver los puntos en el visualizador

Mirar la terminal del v6:


Punto 50 | (-532.05, 162.03)

Punto 100 | (-531.59, 162.74)

...


4. Pulsa **"Save Page"**

---

## 📸 Después de crear las 2 páginas, pásame foto del Wiki

Deberías tener:

Pages

├── Home

├── 📋 Configuración de WSL2 ROS 2 Jazzy...

├── 🚗 Control-de-la-Lancha

│ └── Visualizador v6 - Código ← NUEVA

├── ⚡ GPU-Acceleration

├── 📦 Instalación

│ └── Setup Ubuntu Nativo - Proyecto WAM-V ← YA HICISTE

├── 🧭 Navegación Autónoma

└── 🎮 Cómo lanzar el sistema completo ← NUEVA
