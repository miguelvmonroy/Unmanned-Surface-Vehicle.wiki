🎯 Objetivo
Documentar la configuración validada del entorno de simulación para el desarrollo de un controlador PSO + SMC aplicado a una lancha de dos motores (USV) con perturbaciones marinas, usando WSL2 sobre Windows 11 y Gazebo Harmonic como simulador físico.

Este README cubre únicamente la preparación del entorno y la validación gráfica. La instalación de VRX, el modelo WAM-V y la integración con Python/RViz se documentarán en un README posterior.


🧱 Entorno validado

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


Elemento | Versión /   Estado
-- | --
Sistema   anfitrión | Windows 11
Capa de   virtualización | WSL 2
Distribución | Ubuntu 24.04 (noble)
Middleware | ROS 2 Jazzy Jalisco
Simulador | Gazebo Harmonic   8.11.0 (gz sim)
Renderizador   OpenGL | llvmpipe (software, LLVM 20.1.2, Mesa 25.2.8)
WSLg | Funcional (ventanas   gráficas en Windows 11)
GPU | No utilizada por WSL2

</body>

</html>


🔍 Diagnóstico inicial

## 1. Verificar el estado de WSL
Desde PowerShell:


wsl --status

Salida esperada en terminal:
Distribución predeterminada: Ubuntu-24.04
Versión predeterminada: 2


## 2. Verificar el canal gráfico (WSLg)
Dentro de WSL:
echo $DISPLAY

Resultado obtenido: :0 → WSLg está activo y las ventanas de Linux pueden mostrarse en Windows.

## 3. Verificar el renderizador OpenGL
glxinfo -B | grep -E "OpenGL renderer|OpenGL vendor|OpenGL version"

Resultado obtenido:

OpenGL vendor string: Mesa
OpenGL renderer string: llvmpipe (LLVM 20.1.2, 256 bits)
OpenGL version string: 4.5 (Compatibility Profile) Mesa 25.2.8-0ubuntu0.24.04.2


Interpretación: el renderizado es por software (CPU). La GPU no está siendo utilizada por WSL2. Sin este diagnóstico, Gazebo y RViz pueden mostrar pantalla negra o cerrarse inesperadamente.

🛠️ Solución aplicada

## Variable de entorno obligatoria
Se fuerza el renderizado por software de forma explícita para evitar fallos de OpenGL en WSL2:


export LIBGL_ALWAYS_SOFTWARE=1


## Persistencia en ~/.bashrc
Para no escribir la variable en cada sesión, se añadió al final del archivo:

echo 'export LIBGL_ALWAYS_SOFTWARE=1' >> ~/.bashrc
echo 'source /opt/ros/jazzy/setup.bash' >> ~/.bashrc
source ~/.bashrc


Esto garantiza que cada nueva terminal de WSL cargue automáticamente:


* el renderizado por software,

* el entorno de ROS 2 Jazzy.

✅ Verificación de la solución

## 1. Comprobar variables persistentes

En una terminal nueva:

echo "DISPLAY=$DISPLAY"
echo "LIBGL=$LIBGL_ALWAYS_SOFTWARE"
echo "ROS=$ROS_DISTRO"


Salida esperada:


DISPLAY=:0
LIBGL=1
ROS=jazzy

## 2. Verificar ventanas gráficas con xeyes

sudo apt install -y x11-apps mesa-utils
xeyes

Debe aparecer una ventana con dos ojos que siguen el cursor de Windows. Esto confirma que WSLg entrega correctamente las ventanas X11.

## 3. Verificar Gazebo Harmonic

gz sim shapes.sdf

Resultado validado: la GUI de Gazebo Harmonic abre correctamente mostrando el mundo shapes.sdf con plano de suelo, formas geométricas y el panel de entidades.

##⚠️ Limitaciones conocidas
No hay aceleración por GPU en WSL2 con Ubuntu 24.04 en esta configuración. Todo el renderizado 3D se ejecuta en CPU.

Los FPS en Gazebo son bajos (aproximadamente 5–15), pero suficientes para validar lógica de control.

No se debe usar el binario gazebo (Gazebo clásico), ya que no existe en Ubuntu 24.04. El simulador correcto es gz sim (Gazebo Harmonic).

Si en el futuro se requiere mayor rendimiento gráfico, la alternativa es migrar a Ubuntu 22.04 nativo o doble boot.


## 📚 Comandos de referencia rápida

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


Acción | Comando
-- | --
Verificar estado de WSL | wsl   --status (PowerShell)
Verificar canal gráfico | echo   $DISPLAY
Verificar renderizador | glxinfo   -B \| grep "OpenGL renderer"
Probar ventanas X11 | xeyes
Activar ROS 2 Jazzy | source   /opt/ros/jazzy/setup.bash
Ver versión de Gazebo | gz   sim --version
Lanzar Gazebo Harmonic | gz   sim shapes.sdf
Apagar WSL | wsl   --shutdown (PowerShell)



</body>

</html>



