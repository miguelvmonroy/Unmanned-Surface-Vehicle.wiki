## 🎮 Sistema completo — 5 terminales

### Terminal 1: Gazebo + VRX
```bash
cd ~/vrx_ws
source install/setup.bash
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta
```bash

#### Espera: ~45 segundos a que cargue la ventana de Gazebo.