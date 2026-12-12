<div align="center">

<img src="screenshots/darksea.png" alt="Dark Sea Banner" width="600"/>

# 🌊 DARK SEA
### Audio-Based Survival Horror Game

[![Unity](https://img.shields.io/badge/Unity-6000.4.6f1-black?style=for-the-badge&logo=unity)](https://unity.com/)
[![Platform](https://img.shields.io/badge/Platform-WebGL%20%7C%20Windows-blue?style=for-the-badge)](https://darksea-fyp.itch.io/dark-sea)
[![Language](https://img.shields.io/badge/Language-C%23-purple?style=for-the-badge&logo=csharp)](https://docs.microsoft.com/en-us/dotnet/csharp/)
[![UOL](https://img.shields.io/badge/University-UOL%20FYP%202026-red?style=for-the-badge)](#about-the-project)

**An audio-first underwater survival horror prototype. Use sonar to find your way, manage oxygen, and listen for enemies that mimic voices.**  
*Navigate the darkness. Trust only sound.*

[Play the desktop demo](https://darksea-fyp.itch.io/dark-sea) · [Unity setup](#how-to-run-locally) · [Contribute](CONTRIBUTING.md) · [Report a bug](https://github.com/AliHadi-11/DarkSea-Prototype/issues/new/choose)

**Playing for the first time?** Use a desktop browser and keyboard. Headphones are helpful for directional audio.

</div>

---

## Table of Contents

- [About the Project](#about-the-project)
- [Problem Statement](#problem-statement)
- [Features](#features)
- [Gameplay](#gameplay)
- [Controls](#controls)
- [Level Design](#level-design)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How to Run Locally](#how-to-run-locally)
- [Contribute](#contribute)
---

## About the Project

**Dark Sea** is a 3D first-person survival horror game set in a deep underwater environment. Unlike traditional horror games that rely on visual scares, Dark Sea uses **3D spatial audio**, **sonar-based navigation**, and **AI-driven enemies** to explore how sound can help sighted, blind, and low-vision players navigate. Accessibility feedback on this prototype is welcome.

The game was developed as a **Final Year Project** at the **University of Lahore** (BSCS 2022–2026).

> *"We believe accessibility in gaming is not a feature — it's a right."*

---

## Problem Statement

Visual-only cues can make horror games harder to navigate without sight. Dark Sea explores sound-first ways to communicate direction, danger, and resources.

**The prototype explores:**
- 🔊 3D Spatial Audio (directional sound)
- 📡 Sonar Echolocation System
- 🎮 Haptic Feedback (vibration alerts)
- 🤖 Voice-Mimicking AI Enemies

---

## Features

| Feature | Description |
|---|---|
| 📡 **Sonar Navigation** | Press SPACEBAR to emit sound waves — detect walls and enemies by echo |
| 🧠 **Mimic AI** | Level 3 enemies copy human voices to lure and confuse players |
| 🫧 **Oxygen System** | Real-time oxygen depletion — find tanks or suffocate |
| 🗺️ **Minimap HUD** | Circular radar showing player position and enemy blips |
| 👁️ **Accessible Design** | Audio-first navigation; playtest feedback is welcome |
| 🎚️ **Difficulty System** | Easy / Normal / Hard — adjusts oxygen drain and enemy speed |
| 🏆 **Score System** | Points based on oxygen remaining, time, and tanks collected |
| 🔐 **Auth System** | Register & Login with local profile save |
| 📊 **Advanced HUD** | Procedural sonar radar drawn with Painter2D |

---

## Gameplay

The player is a deep-sea diver stranded in a pitch-black underwater maze. Without visual aids, survival depends entirely on **sound and spatial awareness**.

```
Start → Register/Login → Main Menu → Level 1 → Level 2 → Level 3 → Victory
```

### How it Works
1. **Press SPACEBAR** → Sonar ping emits sound waves
2. **Listen to echo** → Detect walls and enemy distance
3. **Check radar** → Minimap shows enemy positions as red blips
4. **Manage oxygen** → Collect glowing tanks to stay alive
5. **Reach the exit** → Beat each level to unlock the next

---

## Controls

| Key | Action |
|---|---|
| `W` / `S` | Move Forward / Backward |
| `A` / `D` | Turn Left / Right |
| `Mouse` | Look Around |
| `SPACEBAR` | **Sonar Ping** + Kill enemy (within 3.5m) |
| `V` | Toggle 1st / 3rd Person Camera |
| `ESC` | Pause Menu |

---

## Level Design

### Level 1 — The Crash 🔴
> *Difficulty: Normal*

- Chase enemy pursues the player
- Learn sonar navigation basics
- Find and reach the **Exit Gate**

### Level 2 — The Trench 🟡
> *Difficulty: Medium*

- Passive patrol enemy (doesn't attack)
- Collect **3 hidden oxygen tanks** to unlock exit
- Resource management challenge

### Level 3 — The Nest 🔴🔴
> *Difficulty: Hard*

- **Hunt enemy** — faster speed, aggressive AI
- **Mimic AI** — copies human voices to deceive you
- Do NOT trust what you hear

---

## Tech Stack

| Technology | Purpose |
|---|---|
| **Unity 6 (6000.4.6f1)** | Game Engine |
| **C#** | Programming Language |
| **NavMesh Agent** | AI Enemy Pathfinding |
| **UI Toolkit (UIDocument)** | HUD, Minimap, Menus |
| **Painter2D** | Procedural Sonar Radar |
| **Unity Physics (Raycast)** | Sonar Detection System |
| **PlayerPrefs** | Local Auth & Save System |
| **WebGL** | Browser Deployment |

---

## Project Structure

```
DarkSea_Prototype/
├── Assets/
│   ├── GameScripts/          # All C# gameplay scripts
│   │   ├── PlayerMovementFinal.cs
│   │   ├── EnemyAI_Final.cs
│   │   ├── OxygenSystem.cs
│   │   ├── SonarSystem.cs
│   │   ├── MinimapHUD.cs
│   │   ├── AdvancedHUD.cs
│   │   └── LevelExit.cs
│   ├── Scenes/               # 10 Unity scenes
│   │   ├── RegisterScene
│   │   ├── LoginScene
│   │   ├── MainMenu
│   │   ├── DarkSea (Level 1)
│   │   ├── Level_2
│   │   └── Level_3
│   ├── Resources/Audio/      # Sound effects & ambience
│   ├── Settings/             # URP render pipeline assets
│   └── Editor/               # Build scripts
├── ProjectSettings/
└── README.md
```

---

## How to Run Locally

### Option 1 — Play in Browser (Recommended)
👉 **[https://darksea-fyp.itch.io/dark-sea](https://darksea-fyp.itch.io/dark-sea)**  
No installation needed. Use a desktop browser and keyboard, then click **Run game**.

### Option 2 — Run in Unity Editor
```bash
# Prerequisites: Unity 6 (6000.4.6f1) with WebGL Build Support

git clone https://github.com/AliHadi-11/DarkSea-Prototype.git
```
1. Open **Unity Hub**
2. Click **"Add project from disk"**
3. Select the cloned folder
4. Open the project
5. Load `Assets/Scenes/RegisterScene.unity`
6. Press **Play**

---

## Contribute

Start with the [Level 1 sonar and oxygen playtest](https://github.com/AliHadi-11/DarkSea-Prototype/issues/1) or read [CONTRIBUTING.md](CONTRIBUTING.md). Bug reports and concrete accessibility observations are welcome. If you enjoyed the prototype, a GitHub star helps others discover it.

## License

This project was developed as an academic Final Year Project at the University of Lahore. All rights reserved © 2026.

---

<div align="center">

**⭐ Star this repo if you found it helpful!**

Made with ❤️ at University of Lahore

</div>
