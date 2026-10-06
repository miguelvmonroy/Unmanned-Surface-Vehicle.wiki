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



## 🚀 Cómo lanzarlo

### Terminal 1: Gazebo + VRX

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


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/migue/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/migue/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#467886" vlink="#96607D">


Parámetro | Descripción | Valor por   defecto
-- | -- | --
PUNTO_B | Coordenadas destino   (x, y) | (-500.0, 200.0)
DISTANCIA_LLEGADA | Umbral para   considerar "llegado" | 3.0   m
POTENCIA_MAX | Potencia máxima de   thrusters | 400
GANANCIA_ANGULO | Kp para corrección de   rumbo | 1.5
DISTANCIA_FRENADO | Distancia donde   empieza a frenar | 10.0 m
</body>
</html>


## Cambiar el destino:
sed -i 's/PUNTO_B = (-500.0, 200.0)/PUNTO_B = (-480.0, 150.0)/' \

  ~/vrx_ws/src/vrx/scripts/controlador_ab.py

###💻 Código fuente

#!/usr/bin/env python3
"""
Controlador A->B para WAM-V con parser de orientacion corregido.
"""

import rclpy
from rclpy.node import Node
from std_msgs.msg import Float64
import subprocess
import re
import threading
import time
import math


PUNTO_B = (-500.0, 200.0)
DISTANCIA_LLEGADA = 3.0
POTENCIA_MAX = 400.0
GANANCIA_ANGULO = 1.5
DISTANCIA_FRENADO = 10.0


class ControladorAB(Node):
    def __init__(self):
        super().__init__('controlador_ab')
        self.pub_left = self.create_publisher(Float64, '/wamv/thrusters/left/thrust', 10)
        self.pub_right = self.create_publisher(Float64, '/wamv/thrusters/right/thrust', 10)
        self.pose_actual = None
        self.heading = 0.0
        self.activo = True
        self.llego = False
        self.reader_thread = threading.Thread(target=self.leer_gz_stream, daemon=True)
        self.reader_thread.start()
        self.timer = self.create_timer(0.05, self.control)
        self.get_logger().info(f'Controlador A->B iniciado. Destino: {PUNTO_B}')

    def leer_gz_stream(self):
        while self.activo:
            try:
                proc = subprocess.Popen(
                    ['gz', 'topic', '-e', '-t', '/world/sydney_regatta/dynamic_pose/info'],
                    stdout=subprocess.PIPE, stderr=subprocess.DEVNULL, text=True, bufsize=1
                )
                buffer = ""
                for line in iter(proc.stdout.readline, ''):
                    if not self.activo:
                        break
                    buffer += line
                    if 'name: "wamv"' in buffer and 'position {' in buffer and 'orientation {' in buffer:
                        try:
                            pos_match = re.search(
                                r'name:\s*"wamv".*?position\s*\{\s*x:\s*([-\d.eE+]+)\s*y:\s*([-\d.eE+]+)\s*z:\s*([-\d.eE+]+)\s*\}',
                                buffer, re.DOTALL)
                            ori_match = re.search(
                                r'name:\s*"wamv".*?orientation\s*\{\s*x:\s*([-\d.eE+]+)\s*y:\s*([-\d.eE+]+)\s*z:\s*([-\d.eE+]+)\s*w:\s*([-\d.eE+]+)\s*\}',
                                buffer, re.DOTALL)
                            if pos_match and ori_match:
                                x = float(pos_match.group(1))
                                y = float(pos_match.group(2))
                                qx = float(ori_match.group(1))
                                qy = float(ori_match.group(2))
                                qz = float(ori_match.group(3))
                                qw = float(ori_match.group(4))
                                self.pose_actual = (x, y)
                                self.heading = math.atan2(2.0*(qw*qz + qx*qy),
                                                          1.0 - 2.0*(qy*qy + qz*qz))
                                buffer = ""
                        except Exception as e:
                            self.get_logger().error(f'Parse error: {e}')
                    if len(buffer) > 10000:
                        buffer = buffer[-5000:]
                proc.terminate()
            except Exception as e:
                self.get_logger().error(f'Error leyendo: {e}')
                time.sleep(1.0)

    def control(self):
        if self.pose_actual is None:
            return
        x, y = self.pose_actual
        x_b, y_b = PUNTO_B
        dx = x_b - x
        dy = y_b - y
        distancia = math.sqrt(dx*dx + dy*dy)
        if distancia < DISTANCIA_LLEGADA:
            self.pub_left.publish(Float64(data=0.0))
            self.pub_right.publish(Float64(data=0.0))
            if not self.llego:
                self.get_logger().info(f'*** LLEGO *** Dist: {distancia:.2f}m | Pos: ({x:.2f}, {y:.2f})')
                self.llego = True
            return
        self.llego = False
        angulo_destino = math.atan2(dy, dx)
        error_rumbo = angulo_destino - self.heading
        while error_rumbo > math.pi:
            error_rumbo -= 2 * math.pi
        while error_rumbo < -math.pi:
            error_rumbo += 2 * math.pi
        if distancia > DISTANCIA_FRENADO:
            potencia_base = POTENCIA_MAX
        else:
            potencia_base = POTENCIA_MAX * (distancia / DISTANCIA_FRENADO)
        correccion = GANANCIA_ANGULO * error_rumbo * 100.0
        left_power = potencia_base - correccion
        right_power = potencia_base + correccion
        left_power = max(-POTENCIA_MAX, min(POTENCIA_MAX, left_power))
        right_power = max(-POTENCIA_MAX, min(POTENCIA_MAX, right_power))
        self.pub_left.publish(Float64(data=left_power))
        self.pub_right.publish(Float64(data=right_power))
        self.get_logger().info(
            f'Pos: ({x:.1f}, {y:.1f}) | Dist: {distancia:.1f}m | '
            f'Heading: {math.degrees(self.heading):.0f} | '
            f'Error: {math.degrees(error_rumbo):.0f} | '
            f'L: {left_power:.0f} R: {right_power:.0f}'
        )


def main(args=None):
    rclpy.init(args=args)
    nodo = ControladorAB()
    try:
        rclpy.spin(nodo)
    except KeyboardInterrupt:
        pass
    finally:
        nodo.activo = False
        nodo.destroy_node()
        rclpy.shutdown()


if __name__ == '__main__':
    main()



