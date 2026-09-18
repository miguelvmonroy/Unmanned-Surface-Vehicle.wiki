# 🧭 Navegación Autónoma A→B

> Guía completa para hacer navegar la lancha WAM-V de forma autónoma desde el Punto A (boya roja) hasta el Punto B (boya verde) usando ROS 2, Gazebo y VRX.

---

## 📑 Tabla de Contenidos

1. [Requisitos previos](#-requisitos-previos)
2. [Paso 1: Crear el mundo con boyas](#-paso-1-crear-el-mundo-con-boyas)
3. [Paso 2: Configurar posición inicial](#-paso-2-configurar-posición-inicial-de-la-lancha)
4. [Paso 3: Lanzar la simulación](#-paso-3-lanzar-la-simulación)
5. [Paso 4: Crear el nodo de navegación](#-paso-4-crear-el-nodo-de-navegación)
6. [Paso 5: Ejecutar la navegación autónoma](#-paso-5-ejecutar-la-navegación-autónoma)
7. [Paso 6: Verificar el progreso](#-paso-6-verificar-el-progreso)
8. [Problemas conocidos](#-problemas-conocidos-y-soluciones)
9. [Tópicos ROS 2](#-tópicos-ros-2-utilizados)
10. [Mejoras futuras](#-mejoras-futuras)
11. [Referencias](#-referencias)

---

## 📋 Requisitos previos

Antes de empezar, asegúrate de tener instalado y funcionando:

| Requisito | Estado |
|-----------|--------|
| Gazebo Harmonic | ✅ |
| ROS 2 Jazzy | ✅ |
| VRX compilado | ✅ |
| Mundo personalizado `waypoint_race.sdf` | ✅ |
| Archivo de configuración `waypoint_race_config.yaml` | ✅ |

> 📖 Ver también: [Instalación](Instalación) · [Control de la Lancha](Control-de-la-Lancha)

---

## 🌊 Paso 1: Crear el mundo con boyas

### 1.1 Copiar el mundo base

```bash
cd ~/vrx_ws/src/vrx/vrx_gz/worlds/
cp sydney_regatta.sdf waypoint_race.sdf


## 1.2 Agregar las boyas A y B
Abre el archivo waypoint_race.sdf e inserta antes de </world>:

<!-- ============================================ -->
<!-- PUNTO A - BOYA ROJA (Inicio)                 -->
<!-- ============================================ -->
<model name="buoy_point_a">
  <static>true</static>
  <pose>-5 0 0 0 0 0</pose>
  <link name="link">
    <visual name="visual">
      <geometry>
        <cylinder>
          <radius>0.5</radius>
          <length>1.5</length>
        </cylinder>
      </geometry>
      <material>
        <ambient>1 0 0 1</ambient>
        <diffuse>1 0 0 1</diffuse>
        <specular>0.5 0.5 0.5 1</specular>
      </material>
    </visual>
  </link>
</model>

<!-- ============================================ -->
<!-- PUNTO B - BOYA VERDE (Meta)                  -->
<!-- ============================================ -->
<model name="buoy_point_b">
  <static>true</static>
  <pose>50 0 0 0 0 0</pose>
  <link name="link">
    <visual name="visual">
      <geometry>
        <cylinder>
          <radius>0.5</radius>
          <length>1.5</length>
        </cylinder>
      </geometry>
      <material>
        <ambient>0 1 0 1</ambient>
        <diffuse>0 1 0 1</diffuse>
        <specular>0.5 0.5 0.5 1</specular>
      </material>
    </visual>
  </link>
</model>

1.3 Renombrar el mundo
sed -i 's/<world name="sydney_regatta">/<world name="waypoint_race">/' waypoint_race.sdf

1.4 Copiar a la carpeta instalada
cp waypoint_race.sdf ~/vrx_ws/install/share/vrx_gz/worlds/
---
## 🎯 Paso 2: Configurar posición inicial de la lancha
2.1 Crear archivo de configuración

cat > ~/vrx_ws/src/vrx/vrx_gz/config/waypoint_race_config.yaml << 'EOF'
- model_name: wamv
  model_type: wam-v
  position:
    xyz: [-10, 0, 0.5]
    rpy: [0, 0, 0]
EOF

💡 Nota: Esto coloca la lancha 5 metros antes del Punto A, mirando hacia el este (dirección del Punto B).

## 🚀 Paso 3: Lanzar la simulación

3.1 Terminal 1: Simulación con bridges

cd ~/vrx_ws
source install/setup.bash

ros2 launch vrx_gz competition.launch.py \
  world:=waypoint_race \
  config_file:=$HOME/vrx_ws/src/vrx/vrx_gz/config/waypoint_race_config.yaml \
  sim_mode:=full

3.2 Verificar que aparece
✅ Gazebo con el mundo waypoint_race
✅ Boya roja (A) en (-5, 0, 0)
✅ Boya verde (B) en (50, 0, 0)
✅ Lancha WAM-V en (-10, 0, 0.5)


3.3 Verificar tópicos (opcional)
En otra terminal:

source ~/vrx_ws/install/setup.bash
ros2 topic list | grep -E "thrust|pose"

Deberías ver:

/wamv/pose
/wamv/thrusters/left/thrust
/wamv/thrusters/right/thrust

## 🐍 Paso 4: Crear el nodo de navegación

4.1 Crear el archivo

cat > ~/vrx_ws/src/vrx/scripts/navegacion_ab.py << 'PYEOF'
#!/usr/bin/env python3
"""
Nodo de Navegación Autónoma A→B para WAM-V
Lee la posición real de Gazebo con subprocess y controla los propulsores
"""

import rclpy
from rclpy.node import Node
from std_msgs.msg import Float64
import math
import subprocess
import re
import threading
import time


class NavegacionAB(Node):
    def __init__(self):
        super().__init__('navegacion_ab')
        
        # Puntos A y B
        self.punto_a = (-5.0, 0.0)
        self.punto_b = (50.0, 0.0)
        
        # Control
        self.velocidad = 60.0
        self.tolerancia = 2.0
        
        # Estado
        self.posicion_actual = None
        self.posicion_lock = threading.Lock()
        self.mision_completada = False
        
        # Publicadores
        self.left_pub = self.create_publisher(Float64, '/wamv/thrusters/left/thrust', 10)
        self.right_pub = self.create_publisher(Float64, '/wamv/thrusters/right/thrust', 10)
        
        # Hilo lector de posición
        self.reader_thread = threading.Thread(target=self.leer_posicion_loop, daemon=True)
        self.reader_thread.start()
        
        # Timer de control
        self.timer = self.create_timer(0.5, self.control_loop)
        
        self.get_logger().info('🚤 NAVEGACIÓN A→B INICIADA')
        self.get_logger().info(f'   A: {self.punto_a} → B: {self.punto_b}')
    
    def leer_posicion_loop(self):
        """Lee posición real de Gazebo usando subprocess"""
        while not self.mision_completada:
            try:
                result = subprocess.run(
                    ['gz', 'model', '-m', 'wamv', '-p'],
                    capture_output=True, text=True, timeout=10.0
                )
                if result.returncode == 0:
                    match = re.search(r'\[([-\d.]+)\s+([-\d.]+)\s+([-\d.]+)\]', result.stdout)
                    if match:
                        x = float(match.group(1))
                        y = float(match.group(2))
                        with self.posicion_lock:
                            self.posicion_actual = (x, y)
            except Exception:
                pass
            time.sleep(0.5)
    
    def calcular_distancia(self, p1, p2):
        dx = p2[0] - p1[0]
        dy = p2[1] - p1[1]
        return math.sqrt(dx*dx + dy*dy)
    
    def set_thrust(self, izq, der):
        msg_i = Float64(); msg_i.data = float(izq)
        msg_d = Float64(); msg_d.data = float(der)
        self.left_pub.publish(msg_i)
        self.right_pub.publish(msg_d)
    
    def control_loop(self):
        if self.mision_completada:
            return
        
        with self.posicion_lock:
            pos = self.posicion_actual
        
        if pos is None:
            self.get_logger().info('⏳ Esperando posición...', throttle_duration_sec=2.0)
            return
        
        dist = self.calcular_distancia(pos, self.punto_b)
        dist_total = self.calcular_distancia(self.punto_a, self.punto_b)
        progreso = max(0, min(100, (1 - dist/dist_total) * 100))
        
        self.get_logger().info(
            f'📍 ({pos[0]:.1f}, {pos[1]:.1f}) | Dist B: {dist:.1f}m | Prog: {progreso:.0f}%',
            throttle_duration_sec=1.0
        )
        
        # ¿Llegamos?
        if dist < self.tolerancia:
            self.get_logger().info('🎉 ¡MISIÓN COMPLETADA!')
            self.set_thrust(0.0, 0.0)
            self.mision_completada = True
            return
        
        # ¿Nos pasamos?
        if pos[0] > self.punto_b[0] + 3:
            self.get_logger().info(f'⚠️ Pasamos el Punto B')
            self.set_thrust(0.0, 0.0)
            self.mision_completada = True
            return
        
        # Control de rumbo basado en error lateral
        error_y = pos[1] - self.punto_b[1]
        correccion = max(min(error_y * 5.0, 30.0), -30.0)
        
        self.set_thrust(self.velocidad - correccion, self.velocidad + correccion)


def main(args=None):
    rclpy.init(args=args)
    nodo = NavegacionAB()
    try:
        rclpy.spin(nodo)
    except KeyboardInterrupt:
        pass
    finally:
        stop = Float64(); stop.data = 0.0
        nodo.left_pub.publish(stop)
        nodo.right_pub.publish(stop)
        nodo.destroy_node()
        rclpy.shutdown()


if __name__ == '__main__':
    main()
PYEOF


4.2 Hacer ejecutable

chmod +x ~/vrx_ws/src/vrx/scripts/navegacion_ab.py


## 🎮 Paso 5: Ejecutar la navegación autónoma
5.1 Terminal 2: Navegación

cd ~/vrx_ws/src/vrx/scripts
python3 navegacion_ab.py

5.2 Salida esperada

==================================================
🚤 NAVEGACIÓN AUTÓNOMA A→B INICIADA
   Punto A: (-5.0, 0.0)
   Punto B: (50.0, 0.0)
==================================================
📍 (-10.0, 0.0) | Dist a B: 60.0m | Progreso: 0%
📍 (-8.9, -0.1) | Dist a B: 58.9m | Progreso: 1%
📍 (-7.8, -0.1) | Dist a B: 57.8m | Progreso: 3%
...
📍 (48.5, -0.2) | Dist a B: 1.6m | Progreso: 97%
🎉 ¡MISIÓN COMPLETADA!

## 🔍 Paso 6: Verificar el progreso

Ver posición en tiempo real
watch -n 1 'gz model -m wamv -p 2>&1 | grep -A 2 "Pose"'


Ver comandos de propulsores

ros2 topic echo /wamv/thrusters/left/thrust
ros2 topic echo /wamv/thrusters/right/thrust


<html>
<body>
<!--StartFragment--><h2 style="font: 700 22px / 32px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; margin: 32px 0px 16px; color: rgb(15, 17, 21); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="">⚠️ Problemas conocidos y soluciones</span></h2><h3 style="font: 700 20px / 30px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; margin: 32px 0px 16px; color: rgb(15, 17, 21); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="">Problema 1: Timeouts con </span><code style="box-sizing: border-box; font-style: inherit; font-variant: inherit; font-weight: inherit; font-stretch: inherit; line-height: inherit; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; font-language-override: inherit; font-family: Menlo, Monaco, Consolas, &quot;Cascadia Mono&quot;, &quot;Ubuntu Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Liberation Mono&quot;, &quot;JetBrains Mono&quot;, &quot;Fira Code&quot;, Cousine, &quot;Roboto Mono&quot;, &quot;Courier New&quot;, Courier, sans-serif, system-ui; background-color: rgb(235, 238, 242); border-radius: 6px; align-items: center; padding: 0px 5px; display: inline-flex; font-size: inherit;">gz model</code></h3><div class="ds-scroll-area ds-scroll-area--show-on-focus-within ds-scroll-area--enabled _1210dd7 c03cafe9" style="--dsl-scroll-area-gutters-disappear-delay: 1s; z-index: 0; position: relative; overflow: auto; scrollbar-width: none; color: rgb(15, 17, 21); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; --container-height: 93px;"><div class="ds-scroll-area__gutters" style="--dsl-scroll-area-scrollbar-bg: #e5e5e5; --dsl-scroll-area-scrollbar-hover: #d4d4d4; pointer-events: none; z-index: 1000; transition: opacity 0.1s ease-out 1s; opacity: 1 !important; display: block; --container-height: 93px; position: sticky; top: 0px; left: 0px; right: 0px; width: 752.031px; height: 0px;"><div class="ds-scroll-area__horizontal-gutter" style="position: absolute; left: 0px; right: 0px; display: block; top: 79px; height: 8px;"></div><div class="ds-scroll-area__vertical-gutter" style="position: absolute; right: 3px; top: 3px; bottom: -90px; width: 8px;"></div></div>
Síntoma | Causa | Solución
-- | -- | --
Error leyendo posición: timed out | Gazebo saturado | Aumentar timeout a 10s

</div><!--EndFragment-->
</body>
</html>