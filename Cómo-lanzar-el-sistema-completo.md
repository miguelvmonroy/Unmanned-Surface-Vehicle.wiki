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

### 🛑 Cómo detener todo

En cada terminal, pulsa Ctrl+C.

O en una terminal nueva:

pkill -9 -f "gz sim"

pkill -9 -f "ros2 launch"

pkill -9 -f "parameter_bridge"

pkill -9 -f "visualizar_trayectoria"

pkill -9 -f "rviz2"

pkill -9 -f "ros2 topic pub"



<!DOCTYPE html>

<html>
<head>
</head>

<body>

### 🎯 Thrusters: cómo mover el WAM-V

izquierdo | Derecho | Movimiento
-- | -- | --
300 | 300 | Adelante recto
500 | 200 | Gira a la derecha
200 | 500 | Gira a la izquierda
-300 | -300 | Atrás
300 | -300 | Gira sobre su eje


</body>

</html>


###  📊 Verificar que funciona

Pose en Gazebo (95 Hz)

timeout 10 ros2 topic hz /wamv/pose

###  Visualizador (20 Hz)

timeout 10 ros2 topic hz /trayectoria_wamv

###  Ver los procesos activos

ps aux | grep -E "gz sim|ros2 launch|visualizar|rviz" | grep -v grep


###  ⚠️ Problemas comunes

## No aparece el WAM-V en Gazebo

Espera 45 seg más. La carga es lenta por el mar y las físicas.

## El visualizador no muestra puntos

Los thrusters no están corriendo. Lanza las Terminales 4 y 5.

## RViz2 no dibuja la trayectoria

Verifica que Fixed Frame = wamv/wamv/base_link.

## Tópicos no existen

Falta el source ~/vrx_ws/install/setup.bash en la terminal.