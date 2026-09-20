🧭 Navegación Autónoma A→B
<img width="1023" height="552" alt="image" src="https://github.com/user-attachments/assets/3c92cf16-c703-4297-bea5-bced5abb690d" />


> Guía completa para hacer navegar la lancha WAM-V de forma autónoma desde el Punto A (boya roja) hasta el Punto B (boya verde) usando ROS 2, Gazebo y VRX.

## 📋 Introducción
Esta guía explica cómo hacer que la lancha **WAM-V navegue automáticamente** del Punto A al Punto B en línea recta, usando ROS 2, Gazebo y VRX.

**Objetivo:** La lancha debe navegar de forma autónoma desde la boya roja (Punto A) hasta la boya verde (Punto B), corrigiendo su rumbo según sea necesario.

# 📋 Requisitos previos

Antes de empezar, asegúrate de tener instalado y funcionando:

| Requisito | Estado |
|-----------|--------|
| Gazebo Harmonic | ✅ |
| ROS 2 Jazzy | ✅ |
| VRX compilado | ✅ |
| Mundo personalizado `waypoint_race.sdf` | ✅ |
| Archivo de configuración `waypoint_race_config.yaml` | ✅ |

> 📖 Ver también: [Instalación](Instalación) · [Control de la Lancha](Control-de-la-Lancha)



# Paso 1: Crear el mundo con boyas

### 1.1 Copiar el mundo base


cd ~/vrx_ws/src/vrx/vrx_gz/worlds/
cp sydney_regatta.sdf waypoint_race.sdf


## 1.2 Agregar las boyas A y B
Abre el archivo waypoint_race.sdf e inserta antes de </world>:
#### archivo en xml
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Boyas de Inicio y Meta</h1><p>En el entorno de simulación se utilizan dos boyas como puntos de referencia para definir el inicio y la meta de la trayectoria del vehículo marino autónomo (ASV).</p><ul><li><p><strong>Punto A – Boya Roja:</strong> representa el punto de inicio de la trayectoria.</p></li><li><p><strong>Punto B – Boya Verde:</strong> representa el punto objetivo o meta.</p></li><li><p>Ambas boyas están configuradas como objetos estáticos (<code inline="">static=true</code>).</p></li></ul><h2>Configuración en Gazebo</h2><pre><code class="language-xml">&lt;!-- ============================================ --&gt;
&lt;!-- PUNTO A - BOYA ROJA (Inicio)                 --&gt;
&lt;!-- ============================================ --&gt;
&lt;model name="buoy_point_a"&gt;
  &lt;static&gt;true&lt;/static&gt;
  &lt;pose&gt;-5 0 0 0 0 0&lt;/pose&gt;

  &lt;link name="link"&gt;
    &lt;visual name="visual"&gt;
      &lt;geometry&gt;
        &lt;cylinder&gt;
          &lt;radius&gt;0.5&lt;/radius&gt;
          &lt;length&gt;1.5&lt;/length&gt;
        &lt;/cylinder&gt;
      &lt;/geometry&gt;

      &lt;material&gt;
        &lt;ambient&gt;1 0 0 1&lt;/ambient&gt;
        &lt;diffuse&gt;1 0 0 1&lt;/diffuse&gt;
        &lt;specular&gt;0.5 0.5 0.5 1&lt;/specular&gt;
      &lt;/material&gt;
    &lt;/visual&gt;
  &lt;/link&gt;
&lt;/model&gt;


&lt;!-- ============================================ --&gt;
&lt;!-- PUNTO B - BOYA VERDE (Meta)                  --&gt;
&lt;!-- ============================================ --&gt;
&lt;model name="buoy_point_b"&gt;
  &lt;static&gt;true&lt;/static&gt;
  &lt;pose&gt;50 0 0 0 0 0&lt;/pose&gt;

  &lt;link name="link"&gt;
    &lt;visual name="visual"&gt;
      &lt;geometry&gt;
        &lt;cylinder&gt;
          &lt;radius&gt;0.5&lt;/radius&gt;
          &lt;length&gt;1.5&lt;/length&gt;
        &lt;/cylinder&gt;
      &lt;/geometry&gt;

      &lt;material&gt;
        &lt;ambient&gt;0 1 0 1&lt;/ambient&gt;
        &lt;diffuse&gt;0 1 0 1&lt;/diffuse&gt;
        &lt;specular&gt;0.5 0.5 0.5 1&lt;/specular&gt;
      &lt;/material&gt;
    &lt;/visual&gt;
  &lt;/link&gt;
&lt;/model&gt;
</code></pre><h2>Parámetros</h2>
Parámetro | Punto A | Punto B
-- | -- | --
Nombre | buoy_point_a | buoy_point_b
Función | Inicio | Meta
Posición X | -5 m | 50 m
Posición Y | 0 m | 0 m
Posición Z | 0 m | 0 m
Radio | 0.5 m | 0.5 m
Altura | 1.5 m | 1.5 m
Color | Rojo | Verde
Estático | Sí | Sí

<h3>Interpretación de la posición</h3><p>La etiqueta:</p><pre><code class="language-xml">&lt;pose&gt;-5 0 0 0 0 0&lt;/pose&gt;
</code></pre><p>define la posición y orientación del modelo:</p><pre><code class="language-text">X Y Z Roll Pitch Yaw
</code></pre><p>Por lo tanto:</p><ul><li><p><strong>Punto A:</strong> <code inline="">(-5, 0, 0)</code></p></li><li><p><strong>Punto B:</strong> <code inline="">(50, 0, 0)</code></p></li></ul><p>La distancia longitudinal entre ambos puntos es de <strong>55 m</strong>, considerando que ambos se encuentran sobre el eje X.</p><p>Esta configuración permite utilizar la boya roja como punto inicial y la boya verde como punto objetivo para evaluar la planificación de trayectoria y el seguimiento de trayectoria del ASV.</p></body></html><!--EndFragment-->
</body>
</html>

1.3 Renombrar el mundo
sed -i 's/<world name="sydney_regatta">/<world name="waypoint_race">/' waypoint_race.sdf

1.4 Copiar a la carpeta instalada
cp waypoint_race.sdf ~/vrx_ws/install/share/vrx_gz/worlds/

## Paso 2: Configurar posición inicial
2.1 Crear archivo de configuración

cat > ~/vrx_ws/src/vrx/vrx_gz/config/waypoint_race_config.yaml << 'EOF'
- model_name: wamv
  model_type: wam-v
  position:
    xyz: [-10, 0, 0.5]
    rpy: [0, 0, 0]
EOF

💡 Nota: Esto coloca la lancha 5 metros antes del Punto A, mirando hacia el este.


---
## Paso 3: Lanzar la simulación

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

## Paso 4: Crear el nodo de navegación

4.1 Crear el archivo

cat > ~/vrx_ws/src/vrx/scripts/navegacion_ab.py << 'PYEOF'
#!/usr/bin/env python3

Nodo de Navegación Autónoma A→B para WAM-V
Lee la posición real de Gazebo con subprocess y controla los propulsores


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


## Paso 5: Ejecutar la navegación autónoma
5.1 Terminal 2: Navegación

cd ~/vrx_ws/src/vrx/scripts
python3 navegacion_ab.py

5.2 Salida esperada


🚤 NAVEGACIÓN AUTÓNOMA A→B INICIADA
   Punto A: (-5.0, 0.0)
   Punto B: (50.0, 0.0)

📍 (-10.0, 0.0) | Dist a B: 60.0m | Progreso: 0%

📍 (-8.9, -0.1) | Dist a B: 58.9m | Progreso: 1%

📍 (-7.8, -0.1) | Dist a B: 57.8m | Progreso: 3%

📍 (48.5, -0.2) | Dist a B: 1.6m | Progreso: 97%

🎉 ¡MISIÓN COMPLETADA!

## Paso 6: Verificar el progreso

Ver posición en tiempo real
watch -n 1 'gz model -m wamv -p 2>&1 | grep -A 2 "Pose"'


Ver comandos de propulsores

ros2 topic echo /wamv/thrusters/left/thrust
ros2 topic echo /wamv/thrusters/right/thrust

# ⚠️ Problemas conocidos y soluciones

### Problema 1: Timeouts con gz model
Síntoma: El script muestra Error leyendo posición: timed out

Causa: Gazebo está saturado procesando la simulación.

Solución: Aumentar el timeout en el script o reducir la carga de sensores.

### Problema 2: La lancha deriva y no llega al Punto B
Síntoma: La lancha avanza pero se desvía lateralmente.

Causa: El control es proporcional y no hay control de heading real.

Solución: Ver sección "Mejoras futuras".

### Problema 3: El parameter_bridge muere con exit code -11
Síntoma: Los tópicos ROS 2 no aparecen.

Causa: Segfault por falta de memoria en WSL.

Solución:

# Aumentar memoria en .wslconfig (Windows)
notepad %USERPROFILE%\.wslconfig

### Agregar:

[wsl2]
memory=8GB
processors=4


Luego en PowerShell:

wsl --shutdown

# 🚀 Mejoras futuras

## Mejora 1: Control PID completo
Actualmente el control es simple (proporcional). Un PID completo mejoraría la precisión:

# Próximamente: PID con término integral y derivativo
correccion = kp * error + ki * integral + kd * derivada

## Mejora 2: Leer heading del IMU
Usar el IMU para saber la orientación real de la lancha:

from sensor_msgs.msg import Imu
self.imu_sub = self.create_subscription(Imu, '/wamv/sensors/imu/imu/data', self.imu_callback, 10)


## Mejora 3: Múltiples waypoints
Extender el script para navegar por varios puntos:

self.waypoints = [(-5, 0), (20, 5), (35, -5), (50, 0)]
# Navegar al waypoint actual, luego al siguiente

# 📊 Parámetros ajustables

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
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:#0F1115;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;}
.font6
	{color:#0F1115;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Consolas, monospace;
	mso-font-charset:0;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{text-align:center;
	border:.5pt solid windowtext;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Parámetro | Default | Descripción
-- | -- | --
velocidad | 60 | Potencia de   propulsores (0-100)
tolerancia | 2 | Distancia para   "llegada" (m)
timeout (subprocess) | 10 | Timeout para gz model (s)



</body>

</html>


