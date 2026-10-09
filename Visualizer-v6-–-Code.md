## 📄 Description

Python script that:
1. Reads `/world/sydney_regatta/dynamic_pose/info` from Gazebo using `gz topic -e`
2. Parses the WAM-V position using regex
3. Publishes a `LINE_STRIP` Marker to `/trayectoria_wamv`
4. RViz2 renders it in real-time

**Location:** `~/vrx_ws/src/vrx/scripts/visualizar_trayectoria_v6.py`



## 🚀 How to launch

### Terminal 1: Gazebo + VRX
cd ~/vrx_ws

source install/setup.bash

ros2 launch vrx_gz competition.launch.py ​​world:=sydney_regatta

### Terminal 2: Visualizer v6

source ~/vrx_ws/install/setup.bash

python3 ~/vrx_ws/src/vrx/scripts/visualizar_trayectoria_v6.py


### Terminal 3: RViz2
source ~/vrx_ws/install/setup.bash

rviz2


### Terminals 4 & 5: Thrusters (to move the WAM-V)
#### Terminal 4
ros2 topic pub -r 20 /wamv/thrusters/left/thrust std_msgs/msg/Float64 "data: 300.0"

#### Terminal 5
ros2 topic pub -r 20 /wamv/thrusters/right/thrust std_msgs/msg/Float64 "data: 300.0"


### 🎯 RViz2 Configuration (first time)

Fixed Frame: wamv/wamv/base_link

Add → By topic → /trayectoria_wamv → Marker

Target Frame: wamv/wamv/base_link

Distance: 30

Focal Point: X=0, Y=0, Z=0



### 🛑 How to stop all

In each terminal, press Ctrl+C.

Or in a new terminal:

pkill -9 -f "gz sim"

pkill -9 -f "ros2 launch"

pkill -9 -f "parameter_bridge"

pkill -9 -f "visualizar_trayectoria"

pkill -9 -f "rviz2"

pkill -9 -f "ros2 topic pub"

### 🎯 Thrusters: how to move the WAM-V

<!DOCTYPE html>

<html>
<head>
</head>

<body>

Left | Right | Movement |

-- | -- | -- | --

300 | 300 | Straight ahead |

500 | 200 | Turn right |

200 | 500 | Turn left |

-300 | -300 | Reverse |

300 | -300 | Spin in place |


</body>

</html>


###  📊 Verify it's working
Pose frequency

timeout 10 ros2 topic hz /wamv/pose

// Expected: ~95 Hz



###  Visualizer frequency

timeout 10 ros2 topic hz /trayectoria_wamv

// Expected: ~20 Hz

###   View the points in the visualizer

Check the v6 terminal:


Point 50 | (-532.05, 162.03)

Point 100 | (-531.59, 162.74)