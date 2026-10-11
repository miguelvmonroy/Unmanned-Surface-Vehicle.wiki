# 🎯 Controlador Proporcional Puro (P) — README 1

> **ES:** Implementación y análisis experimental del controlador proporcional puro `u = Kp · e` aplicado al WAM-V en el simulador VRX (Sydney Regatta).

> **EN:** Implementation and experimental analysis of the pure proportional controller `u = Kp · e` applied to the WAM-V in the VRX simulator (Sydney Regatta).

---

## 📋 Objetivo / Objective

**ES**
Implementar un controlador **proporcional puro** de la forma:

$$u = K_p \cdot e$$

donde:

- $u$ = señal de control (velocidad lineal aplicada a ambos thrusters)
- $K_p$ = ganancia proporcional (ajustable como variable global)
- $e$ = error de posición = $\sqrt{(X - X_G)^2 + (Y - Y_G)^2}$

El objetivo es **observar el comportamiento del WAM-V** navegando hacia un punto goal (B) desde una posición inicial (A), y **analizar el efecto de un controlador P puro sobre la trayectoria**.

**EN**
Implement a **pure proportional** controller of the form:

$$u = K_p \cdot e$$

where:

- $u$ = control signal (linear speed applied to both thrusters)
- $K_p$ = proportional gain (adjustable as a global variable)
- $e$ = position error = $\sqrt{(X - X_G)^2 + (Y - Y_G)^2}$

The goal is to **observe the WAM-V's behavior** navigating toward a goal point (B) from an initial position (A), and **analyze the effect of a pure P controller on the trajectory**.

---

## 🛠️ Entorno / Environment

| Componente / Component | Versión / Version |
|------------------------|-------------------|
| Sistema Operativo / OS | Ubuntu 24.04 nativo / native |
| Framework | ROS 2 Jazzy |
| Simulador / Simulator | Gazebo Harmonic |
| Simulador USV | VRX |
| Mundo / World | `sydney_regatta.sdf` |
| Lenguaje / Language | Python 3.12 |
| Visualización / Visualization | RViz2 + Visualizador v6 |

---

## ⚙️ Variables globales / Global Variables

Todas las variables ajustables están al inicio del script:

```python
# ============================================================
# ============  VARIABLES GLOBALES AJUSTABLES  ===============
# ============================================================

# --- Ganancia proporcional (cámbiala aquí) ---
KP = 1.0

# --- Posición inicial conocida (punto A) ---
X_START = -532.05
Y_START = 162.03

# --- Posición del Goal (punto B) ---
X_GOAL = -560.0
Y_GOAL = 150.0

# --- Límites y umbrales ---
POTENCIA_MAX      = 400.0
DISTANCIA_LLEGADA = 3.0

# --- Topic de Gazebo para leer la pose ---
GZ_POSE_TOPIC = '/world/sydney_regatta/dynamic_pose/info'

# --- Frecuencia de control (Hz) ---
CONTROL_HZ = 20.0

# --- Carpeta del CSV ---
CSV_DIR = os.path.expanduser('~/vrx_ws/logs')
```

<h3><span class="">Descripción / Description</span></h3><div class="ds-scroll-area ds-scroll-area--show-on-focus-within ds-scroll-area--enabled _1210dd7 c03cafe9" style="--container-height: 323px;"><div class="ds-scroll-area__gutters" style="--container-height: 323px; position: sticky; top: 0px; left: 0px; right: 0px; width: 100%; height: 0px;"><div class="ds-scroll-area__horizontal-gutter" style="left: 0px; right: 0px; display: block; top: calc(var(--container-height) - 14px); height: 8px;"></div><div class="ds-scroll-area__vertical-gutter" style="right: 3px; top: 3px; bottom: calc(0px - var(--container-height) + 3px); width: 8px;"></div></div>
Variable | Valor / Value | Descripción / Description
-- | -- | --
KP | 1.0 | Ganancia proporcional / Proportional gain
X_START, Y_START | (-532.05, 162.03) | Posición inicial (A) / Initial position (A)
X_GOAL, Y_GOAL | (-560.00, 150.00) | Posición objetivo (B) / Goal position (B)
POTENCIA_MAX | 400.0 | Saturación de thrusters / Thruster saturation
DISTANCIA_LLEGADA | 3.0 m | Umbral de "llegó" / "Arrived" threshold
CONTROL_HZ | 20 Hz | Frecuencia de control / Control frequency

</div><hr><h2><span class=""></span></h2>