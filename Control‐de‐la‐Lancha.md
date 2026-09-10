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

# 🚀 Control de Propulsores

Este proyecto permite controlar un sistema de propulsores mediante comandos desde el teclado.
Ideal para pruebas de robótica, vehículos autónomos o simuladores.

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


## 🛠️ Requisitos

- Python 3.x
- Biblioteca `keyboard` (o la que estés usando para capturar teclas)

---

## ▶️ Uso

Ejecuta el script principal y usa las teclas indicadas para controlar los propulsores.

```bash
python control_propulsores.py


## 🎮 Notas
Asegúrate de que los propulsores estén correctamente conectados y calibrados antes de usar.

La potencia se ajusta en pasos del 10% sobre el valor actual.

## Licencia
Este proyecto es de uso libre para fines educativos y de investigación.

