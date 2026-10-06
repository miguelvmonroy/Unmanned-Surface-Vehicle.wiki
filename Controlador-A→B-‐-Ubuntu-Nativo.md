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

---

## 🚀 Cómo lanzarlo

### Terminal 1: Gazebo + VRX
```bash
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


<html>
<body>
<!--StartFragment--><h2 style="font: 700 22px / 32px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; margin: 32px 0px 16px; color: rgb(15, 17, 21); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="">⚙️ Parámetros configurables</span></h2><div class="ds-scroll-area ds-scroll-area--show-on-focus-within ds-scroll-area--enabled _1210dd7 c03cafe9" style="--dsl-scroll-area-gutters-disappear-delay: 1s; z-index: 0; position: relative; overflow: auto; scrollbar-width: none; color: rgb(15, 17, 21); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; --container-height: 277px;"><div class="ds-scroll-area__gutters" style="--dsl-scroll-area-scrollbar-bg: #e5e5e5; --dsl-scroll-area-scrollbar-hover: #d4d4d4; pointer-events: none; z-index: 1000; transition: opacity 0.1s ease-out 1s; opacity: 1 !important; display: block; --container-height: 277px; position: sticky; top: 0px; left: 0px; right: 0px; width: 752px; height: 0px;"><div class="ds-scroll-area__horizontal-gutter" style="position: absolute; left: 0px; right: 0px; display: block; top: 263px; height: 8px;"></div><div class="ds-scroll-area__vertical-gutter" style="position: absolute; right: 3px; top: 3px; bottom: -274px; width: 8px;"></div></div>
Parámetro | Descripción | Valor por defecto
-- | -- | --
PUNTO_B | Coordenadas destino (x, y) | (-500.0, 200.0)
DISTANCIA_LLEGADA | Umbral para considerar "llegado" | 3.0 m
POTENCIA_MAX | Potencia máxima de thrusters | 400.0
GANANCIA_ANGULO | Kp para corrección de rumbo | 1.5
DISTANCIA_FRENADO | Distancia donde empieza a frenar | 10.0 m

</div><!--EndFragment-->
</body>
</html>



