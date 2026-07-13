# 🦾 ARM Robotic — Factory Control Platform

Welcome to the **ARM Robotic Factory Simulation**, an advanced WebXR-powered industrial robotics environment. 

This platform provides a highly realistic, interactive 3D simulation of a modern factory floor equipped with 4-DOF robotic manipulators, physics-based gripping, computer vision capabilities, and multi-user synchronization.

> [!NOTE]
> **Repository Status:** This is a public showcase repository. The core source code is maintained in a private repository to protect proprietary algorithms and physics implementations. 

---

## 🌟 Key Features

### 🤖 4-DOF Robotic Manipulators
- High-precision control with Base, Shoulder, Elbow, and Wrist articulation.
- Accurate spatial dimensions and kinematic modeling.

### ⚙️ Physics-Driven Simulation
- Powered by a robust rigid-body physics engine.
- Realistic interactions between robots, boxes, and the environment.
- Precision gripping mechanics with dynamic force calculations (Max grip force: 1200 N).
- Fingertip touch sensors providing accurate collision and load feedback.

### 👁️ Computer Vision & AI
- **Dual Camera System:** Embedded "Body" and "Wrist" cameras on every robot.
- Real-time raycast-based object detection and collision avoidance.
- Live camera feeds integrated directly into the operator's dashboard.

### 🌐 Multi-User Real-Time Synchronization
- Fully synchronized factory state across multiple operators.
- Seamless WebSocket architecture running at a 50ms tick rate.
- Dynamic robot assignment (up to 4 independent operators simultaneously).

### 🥽 WebXR (VR & AR) Integration
- **Immersive VR Mode:** Full support for VR headsets with 3D floating UIs.
- **Controller & Hand Tracking:** Control the robot joints via thumbsticks or intuitive hand gestures (pinch to grab, fist to grip).
- **AR Passthrough:** Overlay the robotic factory directly into your physical environment.

---

## 🏭 The Environment

The platform features a sprawling **60 × 60 × 12 m** industrial scene meticulously designed for realism:
- Automated conveyor belts and multi-level storage shelves.
- Dynamic lighting, procedural textures (brushed metal), and shadow mapping.
- 4 active robotic stations strategically placed for collaborative tasks.

---

## 🛠️ Technology Stack

| Component | Technology Used |
|-----------|-----------------|
| **3D Rendering** | Three.js |
| **Physics Engine** | cannon-es |
| **Real-time Comms** | Node.js, Express, WebSockets |
| **Immersive UI** | WebXR API |
| **Computer Vision** | Three.js Render Targets & Raycasting |

---

## 📩 Contact & Demos

If you are interested in a live demonstration, collaboration, or learning more about the architecture behind this platform, please reach out via GitHub Issues or contact me directly through my profile.

*(Note: Live deployment links will be added here once public hosting is configured).*
