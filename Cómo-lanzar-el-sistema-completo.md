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