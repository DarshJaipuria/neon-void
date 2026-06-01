# Neon Void 🚀
**Harvard CS50x Scratch Project** | [Play the Game Here](https://scratch.mit.edu/projects/1326998112) OR [On My Website](https://darshjaipuria.vercel.app/projects/neon-void) 

## Overview
Neon Void is a fast-paced, object-oriented 2D arcade space shooter. I built this custom game engine from scratch, focusing on state machine logic, memory management, and advanced mathematical rendering techniques bypassing standard engine constraints.

## Technical Implementation
* **Infinite Parallax Scrolling:** Engineered a mathematical coordinate reset system to simulate infinite background velocity without coordinate drift.
* **Vector Particle Engine:** Utilized local variable instantiation to generate randomized, 360-degree radial blast physics that dynamically decay in size and transparency.
* **State Machine Architecture:** Implemented a robust broadcast system to handle transitions between the Boot Sequence, active gameplay, Boss Phase, and UI resolution screens (Win/Loss).
* **Relative Screen Shake:** Designed a global offset algorithm to apply violent camera jitter during impacts without disrupting the underlying parallax scrolling mathematics.

## Controls
* **Arrow Keys:** Navigate ship
* **Spacebar:** Fire Lasers
