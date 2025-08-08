
# Project CHP-1 — Humanoid “Chappie-vibes” Platform (2025)

**Goal:** A humanoid platform that shares the same *brain/character stack* as Project J5 (tracked), with adapters for multiple bodies (Unitree H1, K-Scale K-Bot, Reachy).

## Why now (Public momentum)
- **Generalist robot control:** Foundation policies (e.g., Isaac GR00T lineage) make imitation + RL skills practical across embodiments.
- **Open humanoids & kits:** Options like K-Scale K-Bot and Reachy enable rapid HRI iteration; Unitree H1 provides mature biped locomotion.
- **Edge AI compute:** Jetson Thor/AGX Orin-class modules can host perception, planning, and expressive dialog on-device.
- **Shared “brain”:** Same ROS 2 nodes as J5 (perception, memory, voice, character). Swap locomotion/manipulation adapters per body.
- **Community datasets & sim:** Hugging Face datasets (LeRobot, Open-X-Embodiment) + Isaac Sim/Omniverse for sim2real rehearsal.

## Architecture (high-level)
- **OS/Orchestration:** Ubuntu 22.04 + ROS 2 (Iron/Jazzy).
- **Compute:** Jetson Thor preferred; AGX Orin fallback. External edge box optional for heavier LLM context.
- **Perception:** Head stereo (OAK-D Pro), optional chest depth; 3D/2D LiDAR as needed; IMU; mic array.
- **Locomotion:** Platform adapter layer: `unitree_h1`, `kscale_kbot`, `reachy2` (upper-body only). Common interfaces under `chp1_locomotion`.
- **Manipulation:** MoveIt 2 + Isaac Manipulator; bimanual when available.
- **Simulation:** Isaac Sim scenes for apartment/warehouse; domain randomization presets.
- **Character:** Same FaceRig + **QuirkPolicy** as J5 (no quirks in safety-critical loops).

## Repo layout
- `ros_ws/src/chp1_*` — core ROS 2 packages (bringup, perception, locomotion, manipulation, facerig, character, memory, voice, sim)
- `adapters/*` — platform-specific adapters (H1 / K-Bot / Reachy)
- `mechanical/*` — head/torso/hands mounts and compute bay
- `electronics/*` — power tree, face-mcu, wiring
- `docs/*` — BOM, SAFETY, CONTRIBUTING

## Quick start (Codespaces or local)
### Option A: GitHub Codespaces (CPU)
1. Open in Codespaces (uses `.devcontainer/` setup).
2. Build: `colcon build --symlink-install` in `chp1/ros_ws`
3. Source: `source install/setup.bash`
4. Run minimal bring-up: `ros2 launch chp1_bringup chp1_minimal.launch.py`

### Option B: Local dev (GPU)
- Use Dev Containers with NVIDIA GPU, or native install. For sim, run Isaac Sim locally or on a GPU VM.

## Platform adapters
- **Unitree H1:** gait/pose bridge; state estimator; safety interlocks.
- **K-Scale K-Bot:** control bridge; power/compute bay mount; FaceRig head.
- **Reachy 2:** upper-body-only; great for HRI and manipulation behaviors.

## Roadmap
1) Choose body (or multiple) → 2) Bring-up + safety → 3) FaceRig + Voice parity → 4) Bimanual manipulation MVP → 5) Generalist skills integration → 6) Public demo etiquette.

Licenses: **Apache-2.0 (code)** • **CERN-OHL-S (hardware)** • **CC-BY 4.0 (docs)**
