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
