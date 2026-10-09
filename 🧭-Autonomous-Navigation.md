🧭 Autonomous A→B Navigation
<img width="1023" height="552" alt="image" src="https://github.com/user-attachments/assets/3c92cf16-c703-4297-bea5-bced5abb690d" />


> A complete guide to autonomously navigating the WAM-V boat from Point A (red buoy) to Point B (green buoy) using ROS 2, Gazebo, and VRX.

## 📋 Introduction
This guide explains how to make the **WAM-V boat navigate automatically** from Point A to Point B in a straight line, using ROS 2, Gazebo, and VRX.

**Objective:** The boat must navigate autonomously from the red buoy (Point A) to the green buoy (Point B), correcting its course as necessary.

# 📋 Prerequisites

Before starting, ensure you have the following installed and running:

| Requirement | Status |
|-----------|--------|
| Gazebo Harmonic | ✅ |
| ROS 2 Jazzy | ✅ |
| Compiled VRX | ✅ |
| Custom world `waypoint_race.sdf` | ✅ |
| Configuration file `waypoint_race_config.yaml` | ✅ | > 📖 See also: [Installation](Instalación) · [Boat Control](Control-de-la-Lancha)



# Step 1: Create the world with buoys

### 1.1 Copy the base world


cd ~/vrx_ws/src/vrx/vrx_gz/worlds/
cp sydney_regatta.sdf waypoint_race.sdf


## 1.2 Add buoys A and B
Open the `waypoint_race.sdf` file and insert the following before `</world>`:
#### XML file
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Start and Finish Buoys</h1><p>Two buoys are used in the simulation environment as reference points to define the start and finish of the autonomous surface vehicle (ASV) trajectory.</p><ul><li><p><strong>Point A – Red Buoy:</strong> represents the starting point of the trajectory.</p></li><li><p><strong>Point B – Green Buoy:</strong> represents the target point or finish line.</p></li><li><p>Both buoys are configured as static objects (<code inline="">static=true</code>).</p></li></ul><h2>Gazebo Configuration</h2><pre><code class="language-xml">&lt;!-- ============================================ --&gt;
&lt;!-- POINT A - RED BUOY (Start)                   --&gt;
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
&lt;!-- POINT B - GREEN BUOY (Goal) --&gt;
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
</code></pre><h2>Parameters</h2>
Parameter | Point A | Point B
-- | -- | --
Name | buoy_point_a | buoy_point_b
Function | Start | Finish
X Position | -5 m | 50 m
Y Position | 0 m | 0 m
Z Position | 0 m | 0 m
Radius | 0.5 m | 0.5 m
Height | 1.5 m | 1.5 m
Color | Red | Green
Static | Yes | Yes

<h3>Position interpretation</h3><p>The tag:</p><pre><code class="language-xml">&lt;pose&gt;-5 0 0 0 0 0&lt;/pose&gt;
</code></pre><p>defines the model's position and orientation:</p><pre><code class="language-text">X Y Z Roll Pitch Yaw
</code></pre><p>Therefore:</p><ul><li><p><strong>Point A:</strong> <code inline="">(-5, 0, 0)</code></p></li><li><p><strong>Point B:</strong> <code inline="">(50, 0, 0)</code></p></li></ul><p>The longitudinal distance between the two points is <strong>55 m</strong>, given that both are located on the X-axis.</p><p>This setup allows the red buoy to be used as the starting point and the green buoy as the target point to evaluate the ASV's path planning and path following.</p></body></html><!--EndFragment-->
</body>
</html>

1.3 Rename the world
sed -i 's/<world name="sydney_regatta">/<world name="waypoint_race">/' waypoint_race.sdf

1.4 Copy to the installation folder
cp waypoint_race.sdf ~/vrx_ws/install/share/vrx_gz/worlds/

## Step 2: Configure initial position
2.1 Create configuration file

cat > ~/vrx_ws/src/vrx/vrx_gz/config/waypoint_race_config.yaml << 'EOF'
- model_name: wamv
model_type: