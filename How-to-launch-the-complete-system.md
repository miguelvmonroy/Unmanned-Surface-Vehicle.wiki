# 🎮 Complete System — 5 Terminals

## 🖥️ Terminal Setup

### Terminal 1: Gazebo + VRX

```bash
cd ~/vrx_ws
source install/setup.bash
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta
```

> ⏳ **Wait:** ~45 seconds for the Gazebo window to load.

---

### Terminal 2: Visualizer v6

```bash
source ~/vrx_ws/install/setup.bash
python3 ~/vrx_ws/src/vrx/scripts/visualizar_trayectoria_v6.py
```

> ✅ Wait for message: `"Visualizador v6 iniciado"` (Visualizer v6 started).

---

### Terminal 3: RViz2

```bash
source ~/vrx_ws/install/setup.bash
rviz2
```

> ⚙️ **First time:** configure according to *Visualizer v6 - Code*.

---

### Terminal 4: Left Thruster

```bash
source ~/vrx_ws/install/setup.bash
ros2 topic pub -r 20 /wamv/thrusters/left/thrust std_msgs/msg/Float64 "data: 300.0"
```

---

### Terminal 5: Right Thruster

```bash
source ~/vrx_ws/install/setup.bash
ros2 topic pub -r 20 /wamv/thrusters/right/thrust std_msgs/msg/Float64 "data: 300.0"
```

---

## 🎯 Expected Result

### Gazebo

- WAM-V moving on the water.

### Terminal 2

- Point 50 | `(-532.05, 162.03)` every ~8 sec.

### RViz2

- Orange trajectory being drawn in a curve.

---

## 🎯 Thrusters: How to Move the WAM-V

| Left | Right | Movement       |
| ---- | ----- | -------------- |
| 300  | 300   | Straight ahead |
| 500  | 200   | Turn right     |
| 200  | 500   | Turn left      |
| -300 | -300  | Reverse        |
| 300  | -300  | Spin in place  |

---

## 📊 Verify It's Working

### Pose in Gazebo (95 Hz)

```bash
timeout 10 ros2 topic hz /wamv/pose
```

### Visualizer (20 Hz)

```bash
timeout 10 ros2 topic hz /trayectoria_wamv
```

### View Active Processes

```bash
ps aux | grep -E "gz sim|ros2 launch|visualizar|rviz" | grep -v grep
```

---

## 🛑 How to Stop Everything

Press `Ctrl+C` in each terminal. Or in a new terminal:

```bash
pkill -9 -f "gz sim"
pkill -9 -f "ros2 launch"
pkill -9 -f "parameter_bridge"
pkill -9 -f "visualizar_trayectoria"
pkill -9 -f "rviz2"
pkill -9 -f "ros2 topic pub"
```

---

## ⚠️ Common Issues

### WAM-V does not appear in Gazebo

- Wait another 45 seconds. Loading is slow due to the water and physics.

### The visualizer shows no points

- The thrusters aren't running. Launch **Terminals 4 and 5**.

### RViz2 isn't drawing the trajectory

- Check that `Fixed Frame = wamv/wamv/base_link`.

### Topics do not exist

- You missed running `source ~/vrx_ws/install/setup.bash` in the terminal.