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
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:black;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Segoe UI", sans-serif;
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
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{border:.5pt solid windowtext;
	background:#D9D9D9;
	mso-pattern:black none;}
.xl67
	{text-align:center;
	border:.5pt solid windowtext;}
-->
</style>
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



