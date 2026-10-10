# 🎮 WAM-V Boat Control

## 📋 Introduction

This guide explains how to control the WAM-V boat in the VRX simulator using ROS 2, via both manual control and direct commands.

---

## 🎮 Manual Control Script

### Script location

```bash
cd ~/vrx_ws/src/vrx/scripts
```

Run the control script:

```bash
python3 teleop_wamv.py
```

---

## 🎮 Controls

| Key        | Action             | Description                                       |
|------------|--------------------|---------------------------------------------------|
| `i`        | ⬆️ Forward         | Both thrusters move forward                       |
| `k`        | ⏹️ Stop            | Both thrusters stop                               |
| `j`        | ⬅️ Turn left       | Right thruster moves forward, left moves backward |
| `l`        | ➡️ Turn right      | Left thruster moves forward, right moves backward |
| `q`        | 💪 Increase power  | Increases thrust by **+10%**                      |
| `z`        | 💪 Decrease power  | Reduces thrust by **-10%**                        |
| `Ctrl + C` | ❌ Exit            | Stops thrusters and closes the program            |

---

## 🎮 Direct Thruster Control

### Advance (50% power)

```bash
ros2 topic pub /wamv/thrusters/left/thrust std_msgs/msg/Float64 "{data: 50.0}" --once
ros2 topic pub /wamv/thrusters/right/thrust std_msgs/msg/Float64 "{data: 50.0}" --once
```

### Turn left

```bash
ros2 topic pub /wamv/thrusters/left/thrust std_msgs/msg/Float64 "{data: -50.0}" --once
ros2 topic pub /wamv/thrusters/right/thrust std_msgs/msg/Float64 "{data: 50.0}" --once
```

### Turn right

```bash
ros2 topic pub /wamv/thrusters/left/thrust std_msgs/msg/Float64 "{data: 50.0}" --once
ros2 topic pub /wamv/thrusters/right/thrust std_msgs/msg/Float64 "{data: -50.0}" --once
```

### Arrest

```bash
ros2 topic pub /wamv/thrusters/left/thrust std_msgs/msg/Float64 "{data: 0.0}" --once
ros2 topic pub /wamv/thrusters/right/thrust std_msgs/msg/Float64 "{data: 0.0}" --once
```

---

## 📡 See Thruster Status

### Monitor in real time

Left propeller:

```bash
ros2 topic echo /wamv/thrusters/left/thrust
```

Right propeller:

```bash
ros2 topic echo /wamv/thrusters/right/thrust
```

---

## 🎮 Keyboard Control (Alternative)

If you prefer to use the standard ROS 2 package:

Install (if not present):

```bash
sudo apt install ros-jazzy-teleop-twist-keyboard
```

Run (note: may not operate with WAM-V):

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

> ⚠️ **Note:** This standard method uses `/cmd_vel`, which is not the topic the WAM-V listens to. It is recommended to use the custom script `teleop_wamv.py`.

---

## 🤖 Thruster Control

Manual control system for vehicles with differential thrusters. Allows moving and turning the vehicle by adjusting the power of each motor in real-time.

---

## 🎮 Controls

| Key       | Action             | Description                        |
|-----------|--------------------|------------------------------------|
| `i`       | ⬆️ Forward         | Both thrusters move forward        |
| `k`       | ⏹️ Stop            | Both thrusters stop                |
| `j`       | ⬅️ Turn left       | Right moves forward, left reverses |
| `l`       | ➡️ Turn right      | Left moves forward, right reverses |
| `q`       | 💪 Increase power  | +10% thrust                        |
| `z`       | 💪 Decrease power  | -10% thrust                        |
| `Ctrl+C`  | ❌ Exit            | Stops and closes the control       |

---

## 🚀 Usage

1. Clone the repository:

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

2. Run the program:

```bash
python control.py
```

3. Use the indicated keys to control the thrusters.

---

## 🎮 Controls

| Key       | Action             | Description                        |
|-----------|--------------------|------------------------------------|
| `i`       | ⬆️ Forward         | Both thrusters move forward        |
| `k`       | ⏹️ Stop            | Both thrusters stop                |
| `j`       | ⬅️ Turn left       | Right moves forward, left reverses |
| `l`       | ➡️ Turn right      | Left moves forward, right reverses |
| `q`       | 💪 Increase power  | +10% thrust                        |
| `z`       | 💪 Decrease power  | -10% force                         |
| `Ctrl+C`  | ❌ Exit            | Stops and closes the controller    |

---

## 🚀 Usage

1. Clone the repository:

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

2. Run the program:

```bash
python control.py
```

3. Use the indicated keys to control the thrusters.

---

## ⚙️ Requirements

- Python 3.x
- `keyboard` library (install via `pip install keyboard`)

---

## 📌 Notes

- Power is adjusted in 10% increments of the maximum value.
- The system is designed for vehicles with differential drive (two independent motors).