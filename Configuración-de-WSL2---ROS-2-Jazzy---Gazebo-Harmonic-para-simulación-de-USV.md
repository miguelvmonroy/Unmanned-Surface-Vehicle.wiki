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
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{border:.5pt solid windowtext;
	background:#D9D9D9;
	mso-pattern:black none;}
-->
</style>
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
