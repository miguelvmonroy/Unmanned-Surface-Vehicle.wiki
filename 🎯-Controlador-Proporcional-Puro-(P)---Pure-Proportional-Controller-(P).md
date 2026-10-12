# 🎯 Controlador Proporcional Puro (P) / Pure Proportional Controller (P)

> **ES:** Implementación y análisis experimental del controlador proporcional puro `u = Kp · e` aplicado al WAM-V en el simulador VRX (Sydney Regatta).
>
> **EN:** Implementation and experimental analysis of the pure proportional controller `u = Kp · e` applied to the WAM-V in the VRX simulator (Sydney Regatta).

---

## 🧠 Introducción conceptual / Conceptual Introduction

### 🇪🇸 Español

Un controlador **proporcional (P)** es el tipo más simple de controlador de lazo cerrado. La señal de control `u` es **proporcional al error** `e`:

$$u(t) = K_p \cdot e(t)$$

**Características fundamentales:**

- **Sin término integral (I)**: no elimina el error en estado estacionario.
- **Sin término derivativo (D)**: no amortigua las oscilaciones.
- **Fácil de implementar**: solo una ganancia que ajustar.
- **Respuesta rápida**: reacciona inmediatamente al error.

En este proyecto, el error se define como la **distancia euclidiana** entre la posición actual del WAM-V y el goal:

$$e = \sqrt{(X - X_G)^2 + (Y - Y_G)^2}$$

Donde:

- $(X, Y)$ = posición actual del WAM-V
- $(X_G, Y_G)$ = posición del goal (punto B)

La señal de control `u` se aplica **igual a ambos thrusters**, produciendo un **avance proporcional a la distancia** al goal.

**Limitación conocida:** un P puro sobre distancia **no corrige el rumbo**. Si el WAM-V arranca con un heading que no apunta al goal, se desviará. Esta limitación se demuestra experimentalmente en este documento.

### 🇬🇧 English

A **proportional (P)** controller is the simplest type of closed-loop controller. The control signal `u` is **proportional to the error** `e`:

$$u(t) = K_p \cdot e(t)$$

**Fundamental characteristics:**

- **No integral term (I)**: does not eliminate steady-state error.
- **No derivative term (D)**: does not damp oscillations.
- **Easy to implement**: only one gain to tune.
- **Fast response**: reacts immediately to error.

In this project, the error is defined as the **Euclidean distance** between the WAM-V's current position and the goal:

$$e = \sqrt{(X - X_G)^2 + (Y - Y_G)^2}$$

Where:

- $(X, Y)$ = current WAM-V position
- $(X_G, Y_G)$ = goal position (point B)

The control signal `u` is applied **equally to both thrusters**, producing a **forward motion proportional to the distance** to the goal.

**Known limitation:** a pure P over distance **does not correct heading**. If the WAM-V starts with a heading that does not point to the goal, it will drift away. This limitation is experimentally demonstrated in this document.

---

## 📊 Estructura del CSV / CSV Structure

El script genera un CSV en `~/vrx_ws/logs/` con el siguiente formato:

| Columna | Descripción | Description |
|--------------------------|-------------------|----------------------|
| `t_s` | Tiempo desde inicio (s) | Time since start (s) |
| `left_thrust` | Potencia motor izquierdo | Left thruster power |
| `right_thrust` | Potencia motor derecho | Right thruster power |
| `heading_deg` | Orientación del WAM-V (grados) | WAM-V heading (degrees) |
| `X` | Posición actual X | Current X position |
| `Y` | Posición actual Y | Current Y position |
| `X_start` | Posición inicial X (A) | Initial X (A) |
| `Y_start` | Posición inicial Y (A) | Initial Y (A) |
| `X_goal` | Goal X (B) | Goal X (B) |
| `Y_goal` | Goal Y (B) | Goal Y (B) |
| `error_e` | Error = distancia al goal | Error = distance to goal |
| `u` | Señal de control = Kp · e | Control signal = Kp · e |
| `Kp` | Ganancia usada | Used gain |

### Ejemplo / Example

```text
t_s,left_thrust,right_thrust,heading_deg,X,Y,X_start,Y_start,X_goal,Y_goal,error_e,u,Kp
0.1506,30.2053,30.2053,57.3020,-532.2641,161.9616,-532.0500,162.0300,-560.0000,150.0000,30.2053,30.2053,1.0
```

---

## 📈 Resultados experimentales / Experimental Results

### Corrida con Kp = 1.0 / Run with Kp = 1.0

| Métrica / Metric | Valor / Value |
|--------------------------|-------------------|
| Duración / Duration | 793.1 s (~13 min) |
| Muestras / Samples | 15,860 @ 20 Hz |
| Error inicial / Initial error | 30.21 m |
| Error final / Final error | 243.74 m ⚠️ |
| Posición inicial / Initial position | (-532.26, 161.96) |
| Posición final / Final position | (-407.56, 340.18) |
| Goal (B) | (-560.00, 150.00) |
| ¿Llegó? / Arrived? | ❌ No |

### Observaciones / Observations

**ES**

- El error creció en lugar de disminuir — pasó de 30.21 m a 243.74 m.
- El WAM-V se alejó del goal — navegó en dirección opuesta.
- La señal `u` siguió la ecuación — `u = Kp·e` se cumplió en cada muestra.
- La saturación se alcanzó — cuando `e > 400`, `u` se limitó a 400.

**EN**

- The error grew instead of decreasing — went from 30.21 m to 243.74 m.
- The WAM-V moved away from the goal — sailed in the opposite direction.
- The signal `u` followed the equation — `u = Kp·e` was satisfied in every sample.
- Saturation was reached — when `e > 400`, `u` was capped at 400.

---

## 🔬 Análisis / Analysis

**ES**

El controlador P puro sobre distancia no corrige el rumbo del WAM-V. Cuando el heading inicial del barco no apunta hacia el goal, el WAM-V avanza en la dirección de su proa y se aleja del destino.

Esto **NO es un error del código** — es una limitación estructural del control P puro sobre distancia. La ecuación se cumple perfectamente en cada muestra (15,860 registros verificados), pero el comportamiento del sistema no es el deseado para navegación autónoma.

**EN**

The pure P controller over distance does not correct the WAM-V's heading. When the boat's initial heading does not point toward the goal, the WAM-V moves in the direction of its bow and drifts away from the destination.

This is **NOT a code error** — it's a structural limitation of the pure P controller over distance. The equation is perfectly satisfied at every sample (15,860 records verified), but the system's behavior is not the desired one for autonomous navigation.

---

## 📸 Evidencia visual / Visual Evidence

### Gráfica de análisis / Analysis Plot

![Kp1.0_analisis](https://github.com/user-attachments/assets/e15f440b-08dd-4f26-a713-a8c2f405f6d5)

**6 paneles / 6 panels:**

| # | Panel | Descripción / Description |
|---|---|---|
| 1 | Trayectoria X-Y | Camino del WAM-V alejándose del goal / WAM-V path moving away from goal |
| 2 | Error vs tiempo | El error crece / Error grows |
| 3 | Señal de control | `u = Kp·e` con saturación / `u = Kp·e` with saturation |
| 4 | Orientación | Heading del WAM-V / WAM-V heading |
| 5 | Coordenada X | X alejándose de X_goal / X moving away from X_goal |
| 6 | Coordenada Y | Y alejándose de Y_goal / Y moving away from Y_goal |

### Simulación en Gazebo / Gazebo Simulation

![Gazebo](https://github.com/user-attachments/assets/39992621-0f2c-47be-824f-f5862dc06508)

### Visualización en RViz2 / RViz2 Visualization

![RViz2](https://github.com/user-attachments/assets/57f25ba0-d72f-4b8a-92ce-7d79f48391bb)

### Registro en terminal / Terminal Logs

![Terminal Logs](https://github.com/user-attachments/assets/69bfc67c-c82e-4d8e-9872-76a1c6625b95)

### Registro en Excel / Excel Logs

![Excel Logs](https://github.com/user-attachments/assets/8137189b-6f34-40ca-855b-9e30e5a19e5b)

### Archivo CSV / CSV File

📄 [Kp1.0_corrida_completa.csv](https://github.com/user-attachments/files/33317189/Kp1.0_corrida_completa.csv)

---

## 🧠 Conclusiones / Conclusions

**ES**

1. Se implementó correctamente el controlador P puro ($u = K_p \cdot e$).
2. Se verificó empíricamente la ecuación de control en cada muestra (15,860 registros).
3. Se descubrió una limitación importante: el control P puro sobre distancia **no navega autónomamente**.
4. El WAM-V se aleja del goal cuando su heading inicial no apunta hacia el destino.
5. Se motiva la siguiente fase: añadir un segundo lazo P sobre el error de rumbo, o implementar un controlador cross-track.

**EN**

1. The pure P controller was correctly implemented ($u = K_p \cdot e$).
2. The control equation was empirically verified at every sample (15,860 records).
3. An important limitation was discovered: the pure P controller over distance **does not navigate autonomously**.
4. The WAM-V drifts away from the goal when its initial heading does not point toward the destination.
5. The next phase is motivated: add a second P loop on the heading error, or implement a cross-track controller.

---

## 📁 Archivos generados / Generated Files

```text
controlador proporcional/
├── README1.md                              ← este documento / this document
├── img/
│   ├── Kp1.0_analisis.png
│   ├── gazebo.png
│   ├── rviz.png
│   └── terminal_logs.png
└── csv/
    ├── Kp1.0_corrida_completa.csv          ← 15,860 muestras
    ├── Kp1.0_corrida_completa_analisis.png
    └── graficar.py
```

---

## 🚀 Próximos pasos / Next Steps

1. **README2:** variación de la ganancia Kp (0.5, 1.0, 2.0, 5.0)
2. **Fase 2:** añadir segundo lazo P sobre el error de rumbo
3. **Fase 3:** controlador cross-track
4. **Fase 4:** PSO + SMC (objetivo final)

---

## 🔧 Cómo reproducir / How to Reproduce

### Terminal 1 — Gazebo + VRX

```bash
cd ~/vrx_ws
source install/setup.bash
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta
```

### Terminal 2 — Visualizador v6

```bash
source ~/vrx_ws/install/setup.bash
python3 ~/vrx_ws/src/vrx/scripts/visualizar_trayectoria_v6.py
```

### Terminal 3 — RViz2

```bash
source ~/vrx_ws/install/setup.bash
rviz2
```

### Terminal 4 — Controlador P puro

```bash
source ~/vrx_ws/install/setup.bash
python3 ~/vrx_ws/src/vrx/scripts/controlador_ab_p.py
```

### Análisis del CSV

```bash
python3 ~/Desktop/"proyecto de maestria"/controladores/"controlador proporcional"/csv/graficar.py
```

---

## 📚 Referencias / References

- **Script:** `~/vrx_ws/src/vrx/scripts/controlador_ab_p.py`
- **Simulador:** Gazebo Harmonic + VRX
- **Mundo:** `sydney_regatta.sdf`
- **Visualizador:** `visualizar_trayectoria_v6.py`