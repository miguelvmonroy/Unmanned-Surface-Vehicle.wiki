# 🎯 Objective

To document the validated configuration of the simulation environment for developing a **PSO + SMC controller** applied to a twin-engine USV (Unmanned Surface Vehicle) subject to marine disturbances, using **WSL2 on Windows 11** and **Gazebo Harmonic** as the physics simulator.

> 📝 This README covers only the environment setup and graphical validation. The installation of **VRX**, the **WAM-V model**, and integration with **Python/RViz** will be documented in a subsequent README.

---

## 🧱 Validated Environment

| Element             | Version / Status                                      |
| ------------------- | ----------------------------------------------------- |
| Host system         | Windows 11                                            |
| Virtualization layer| WSL 2                                                 |
| Distribution        | Ubuntu 24.04 (noble)                                  |
| Middleware          | ROS 2 Jazzy Jalisco                                   |
| Simulator           | Gazebo Harmonic 8.11.0 (`gz sim`)                     |
| OpenGL renderer     | llvmpipe (software, LLVM 20.1.2, Mesa 25.2.8)         |
| WSLg                | Functional (graphical windows in Windows 11)          |
| GPU                 | Not used by WSL2                                      |

---

## 🔍 Initial Diagnosis

### 1. Check WSL Status

From **PowerShell**:

```powershell
wsl --status
```

**Expected terminal output:**

```text
Default distribution: Ubuntu-24.04
Default version: 2
```

### 2. Check the Graphics Channel (WSLg)

Inside **WSL**:

```bash
echo $DISPLAY
```

**Result obtained:** `:0` → WSLg is active, and Linux windows can be displayed in Windows.

### 3. Check the OpenGL Renderer

```bash
glxinfo -B | grep -E "OpenGL renderer|OpenGL vendor|OpenGL version"
```

**Result obtained:**

```text
OpenGL vendor string: Mesa
OpenGL renderer string: llvmpipe (LLVM 20.1.2, 256 bits)
OpenGL version string: 4.5 (Compatibility Profile) Mesa 25.2.8-0ubuntu0.24.04.2
```

> 💡 **Interpretation:** rendering is performed via software (CPU). The GPU is not being used by WSL2. Without this diagnosis, Gazebo and RViz might display a black screen or close unexpectedly.

---

## 🛠️ Solution Applied

### Mandatory Environment Variable

Software rendering is explicitly forced to prevent OpenGL failures in WSL2:

```bash
export LIBGL_ALWAYS_SOFTWARE=1
```

### Persistence in `~/.bashrc`

To avoid setting the variable in every session, it was added to the end of the file:

```bash
echo 'export LIBGL_ALWAYS_SOFTWARE=1' >> ~/.bashrc
echo 'source /opt/ros/jazzy/setup.bash' >> ~/.bashrc
source ~/.bashrc
```

This ensures that every new WSL terminal automatically loads:

- software rendering,
- the ROS 2 Jazzy environment.

---

## ✅ Solution Verification

### 1. Check Persistent Variables

In a new terminal:

```bash
echo "DISPLAY=$DISPLAY"
echo "LIBGL=$LIBGL_ALWAYS_SOFTWARE"
echo "ROS=$ROS_DISTRO"
```

**Expected output:**

```text
DISPLAY=:0
LIBGL=1
ROS=jazzy
```

### 2. Verify Graphical Windows with `xeyes`

```bash
sudo apt install -y x11-apps mesa-utils
xeyes
```

A window with two eyes following the Windows cursor should appear. This confirms that **WSLg** is correctly rendering X11 windows.

### 3. Verify Gazebo Harmonic

```bash
gz sim shapes.sdf
```

**Validated result:** The Gazebo Harmonic GUI opens correctly, displaying the `shapes.sdf` world with a ground plane, geometric shapes, and the entities panel.

---

## ⚠️ Known Limitations

- There is **no GPU acceleration** in this WSL2/Ubuntu 24.04 configuration. All 3D rendering runs on the CPU.
- Gazebo FPS is low (approximately **5–15**), but sufficient for validating control logic.
- Do **not** use the `gazebo` binary (Classic Gazebo), as it does not exist in Ubuntu 24.04. The correct simulator is `gz sim` (Gazebo Harmonic).
- If higher graphics performance is required in the future, the alternative is to migrate to **native Ubuntu 22.04** or use a **dual-boot** setup.

---

## 📚 Quick Reference Commands

| Action                 | Command                                              |
| ---------------------- | ---------------------------------------------------- |
| Check WSL Status       | `wsl --status` (PowerShell)                          |
| Check graphic channel  | `echo $DISPLAY`                                      |
| Check renderer         | `glxinfo -B \| grep "OpenGL renderer"`               |
| Test windows X11       | `xeyes`                                              |
| Activate ROS 2 Jazzy   | `source /opt/ros/jazzy/setup.bash`                   |
| See Gazebo version     | `gz sim --version`                                   |
| Launch Gazebo Harmonic | `gz sim shapes.sdf`                                  |
| Turn off WSL           | `wsl --shutdown` (PowerShell)                        |