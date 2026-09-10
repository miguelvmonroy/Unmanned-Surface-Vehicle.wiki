# 🎮 Control de la Lancha WAM-V

## 📋 Introducción

Esta guía explica cómo controlar la lancha WAM-V en el simulador VRX usando ROS 2, tanto con control
manual como con comandos directos.

---

## 🎮 Script de Control Manual

### Ubicación del script:

```bash
cd ~/vrx_ws/src/vrx/scripts


Ejecutar el control:
python3 teleop_wamv.py



---

## 🎮 Controles

| Tecla       | Acción                | Descripción                                          |
|-------------|-----------------------|------------------------------------------------------|
| `i`         | ⬆️ Adelante          | Ambos propulsores avanzan                            |
| `k`         | ⏹️ Detener           | Ambos propulsores se detienen                        |
| `j`         | ⬅️ Girar izquierda   | Propulsor derecho avanza, izquierdo retrocede        |
| `l`         | ➡️ Girar derecha     | Propulsor izquierdo avanza, derecho retrocede        |
| `q`         | 💪 Aumentar potencia | Incrementa la fuerza en un **+10%**                  |
| `z`         | 💪 Disminuir potencia| Reduce la fuerza en un **-10%**                      |
| `Ctrl + C`  | ❌ Salir             | Detiene los propulsores y cierra el programa         |




## 🎮 Control Directo de Propulsores
### Avanzar (50% de potencia):

ros2 topic pub /wamv/thrusters/left/thrust std_msgs/msg/Float64 "{data: 50.0}" --once
ros2 topic pub /wamv/thrusters/right/thrust std_msgs/msg/Float64 "{data: 50.0}" --once

### Girar izquierda:
ros2 topic pub /wamv/thrusters/left/thrust std_msgs/msg/Float64 "{data: -50.0}" --once
ros2 topic pub /wamv/thrusters/right/thrust std_msgs/msg/Float64 "{data: 50.0}" --once

### Girar derecha:
ros2 topic pub /wamv/thrusters/left/thrust std_msgs/msg/Float64 "{data: 50.0}" --once
ros2 topic pub /wamv/thrusters/right/thrust std_msgs/msg/Float64 "{data: -50.0}" --once

### Detener:
ros2 topic pub /wamv/thrusters/left/thrust std_msgs/msg/Float64 "{data: 0.0}" --once
ros2 topic pub /wamv/thrusters/right/thrust std_msgs/msg/Float64 "{data: 0.0}" --once


## 📡 Ver estado de los propulsores
### Monitorear en tiempo real:
# Propulsor izquierdo
ros2 topic echo /wamv/thrusters/left/thrust

# Propulsor derecho
ros2 topic echo /wamv/thrusters/right/thrust


# 🎮 Control por Teclado (Alternativa)
Si prefieres usar el paquete estándar de ROS 2:

# Instalar (si no está)
sudo apt install ros-jazzy-teleop-twist-keyboard

# Ejecutar (nota: puede no funcionar con WAM-V)
ros2 run teleop_twist_keyboard teleop_twist_keyboard

⚠️ Nota: Este método estándar usa /cmd_vel, que no es el tópico que escucha la WAM-V. Se recomienda 
usar el script personalizado teleop_wamv.py.


# 🤖 Control de Propulsores

Sistema de control manual para vehículos con propulsores diferenciales.  
Permite mover y girar el vehículo ajustando la potencia de cada motor en tiempo real.

---

## 🎮 Controles

| Tecla     | Acción               | Descripción |
|-----------|----------------------|-------------|
| `i`       | ⬆️ Adelante          | Ambos propulsores avanzan |
| `k`       | ⏹️ Detener           | Ambos propulsores se detienen |
| `j`       | ⬅️ Girar izquierda   | Derecho avanza, izquierdo retrocede |
| `l`       | ➡️ Girar derecha     | Izquierdo avanza, derecho retrocede |
| `q`       | 💪 Aumentar potencia | +10% de fuerza |
| `z`       | 💪 Disminuir potencia| -10% de fuerza |
| `Ctrl+C`  | ❌ Salir             | Detiene y cierra el control |

---

## 🚀 Uso

1. Clona el repositorio:
   ```bash
   git clone https://github.com/tu-usuario/tu-repo.git
   cd tu-repo


## 🎮 Controles

| Tecla     | Acción               | Descripción                         |
|-----------|----------------------|-------------------------------------|
| `i`       | ⬆️ Adelante          | Ambos propulsores avanzan           |
| `k`       | ⏹️ Detener           | Ambos propulsores se detienen       |
| `j`       | ⬅️ Girar izquierda   | Derecho avanza, izquierdo retrocede |
| `l`       | ➡️ Girar derecha     | Izquierdo avanza, derecho retrocede |
| `q`       | 💪 Aumentar potencia | +10% de fuerza                      |
| `z`       | 💪 Disminuir potencia| -10% de fuerza                      |
| `Ctrl+C`  | ❌ Salir             | Detiene y cierra el control         |

---

## 🚀 Uso

1. Clona el repositorio:
   ```bash
   git clone https://github.com/tu-usuario/tu-repo.git
   cd tu-repo
Ejecuta el programa:

bash
python control.py
Usa las teclas indicadas para controlar los propulsores.


⚙️ Requisitos
Python 3.x

Biblioteca keyboard (instalar con pip install keyboard)

📌 Notas
La potencia se ajusta en pasos del 10% sobre el valor máximo.

El sistema está diseñado para vehículos con tracción diferencial (dos motores independientes).

