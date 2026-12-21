# Gesture Mech — Gesture-Based Robotic Control System

A computer vision and robotics experiment that transforms **hand and finger gestures into real-time robotic actions**.

Gesture Mech uses MediaPipe Hand Landmarker to detect hand movements, classify gestures, and control a procedurally animated mechanical robot through behaviors such as push-ups, running, scanning, deploying, and compiling.

> **Educational / Research Project:** The current implementation controls a simulated on-screen robot rather than a physical robotic system.

## What It Does

The system follows:

**See → Understand → Decide → Act**

- Detects and tracks hands using MediaPipe.
- Extracts 21 hand landmarks.
- Analyzes finger positions, pinch distances, and hand orientation.
- Classifies gestures using geometric features.
- Maps gestures to predefined robot behaviors.
- Smooths robot movements for natural animation.
- Supports automatic and manual modes.
- Displays a real-time futuristic robotics HUD.

## Gesture Behaviors

| Gesture / State | Robot Behavior |
|---|---|
| Fingers mostly closed | `PUSH-UPS` |
| Index finger extended | `RUNNING IMPLEMENTATION` |
| Multiple fingers extended | `SCANNING CODEBASE` |
| Index, middle, and ring extended | `DEPLOYING BUILD` |
| Index and pinch configuration | `MIGRATING MEMORY` |
| Thumb and pinky configuration | `AUTO MODE` |
| Pinch and middle-finger configuration | `COMPILING` |

Gesture recognition currently uses predefined geometric rules and thresholds.

## Agentic AI Concept

The project explores gesture-driven interaction with intelligent robotic systems.

Its perception-to-action pipeline:

1. **Perception** — captures hand movements.
2. **Feature Extraction** — processes hand landmarks.
3. **Interpretation** — classifies gestures.
4. **Decision** — selects a robot behavior.
5. **Action** — executes the corresponding animation.
6. **Feedback** — continuously observes new gestures.

The current implementation uses a rule-based decision system, not a general-purpose LLM-powered agent.

## Tech Stack

- Python
- OpenCV
- MediaPipe Hand Landmarker
- NumPy
- Real-time Gesture Classification
- Temporal Smoothing
- Procedural Robot Animation

## System Architecture

```text
Camera Input
     |
     v
MediaPipe Hand Landmarker
     |
     v
21 Hand Landmarks
     |
     v
Feature Extraction
     |
     v
Gesture Classification
     |
     v
Robot State / Action
     |
     v
Pose Smoothing
     |
     v
Procedural Robot Animation
     |
     v
Visual Feedback
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Gesture-Mech.git
cd Gesture-Mech
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Environment

For Windows Git Bash:

```bash
source venv/Scripts/activate
```

### 4. Install Dependencies

```bash
pip install opencv-python mediapipe numpy
```

## Running the Project

**Webcam Mode:**

```bash
python gesture_mech.py
```

**Demo Mode (without webcam):**

```bash
python gesture_mech.py --demo
```

**Save a Demo Screenshot:**

```bash
python gesture_mech.py --demo --snap demo.png
```

Replace `gesture_mech.py` with your actual Python filename if different.

## Keyboard Controls

| Key | Action |
|---|---|
| `Q` / `ESC` | Exit |
| `H` | Toggle hand landmarks |
| `A` | Toggle automatic mode |
| `S` | Save screenshot |
| `F` | Toggle fullscreen |

## Robot Simulation & HUD

The `Robot` class manages robot pose, movement transitions, and procedural animations.

The application also features a futuristic HUD displaying:

- Agent status and robot mode.
- Real-time FPS.
- Finger activity channels.
- Hand skeleton visualization.
- Gesture-to-robot interaction indicators.
- Automatic and manual mode status.
- Animated terminal and scanning effects.

## Physical Robot Integration

The current implementation is limited to an on-screen simulation. Future hardware integration could use:

- Arduino
- Raspberry Pi
- ESP32
- Servo motors
- Robotic arms
- Humanoid robot platforms

A hardware extension could connect gesture recognition to physical robot commands through a dedicated control layer.

## Limitations

- Uses heuristic, rule-based gesture recognition.
- Currently supports one-hand tracking.
- Gesture meanings are predefined.
- Robot actions are simulated on screen.
- Automatic mode uses predefined behaviors.
- No general-purpose AI planner or physical robot integration is implemented.

## Future Enhancements

- Physical robotic hardware integration.
- Two-hand gesture recognition.
- Natural-language robot commands.
- LLM-based planning and decision-making.
- Custom gesture learning.
- Reinforcement learning for robot behaviors.
- Real-time robot telemetry.
- Closed-loop visual feedback.
- Gesture-based robotic arm control.

## Safety

This project is intended for educational, experimental, and research purposes.

Any future physical deployment should include independent safety controls, hardware movement limits, emergency stops, controlled testing, and human supervision.
