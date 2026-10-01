## 🎮 Sistema completo — 5 terminales

### Terminal 1: Gazebo + VRX

cd ~/vrx_ws

source install/setup.bash

ros2 launch vrx_gz competition.launch.py world:=sydney_regatta


#### Espera: ~45 segundos a que cargue la ventana de Gazebo.


### Terminal 2: Visualizador v6

source ~/vrx_ws/install/setup.bash

python3 ~/vrx_ws/src/vrx/scripts/visualizar_trayectoria_v6.py

Espera: mensaje Visualizador v6 iniciado.


### Terminal 3: RViz2

source ~/vrx_ws/install/setup.bash

rviz2

Primera vez: configurar según Visualizador v6 - Código.

### Terminal 4: Thruster izquierdo

source ~/vrx_ws/install/setup.bash

ros2 topic pub -r 20 /wamv/thrusters/left/thrust std_msgs/msg/Float64 "data: 300.0"

### Terminal 5: Thruster derecho

source ~/vrx_ws/install/setup.bash

ros2 topic pub -r 20 /wamv/thrusters/right/thrust std_msgs/msg/Float64 "data: 300.0"


### 🎯 Resultado esperado

 #### Gazebo: 
 WAM-V moviéndose en el mar

 #### Terminal 2: 
 Punto 50 | (-532.05, 162.03) cada ~8 seg

 #### RViz2: 
 trayectoria naranja dibujándose en curva