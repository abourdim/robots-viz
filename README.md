# 🤖 Robots Viz

**62 phase-stepped visualizers for robotics — made for kids.** From the robot's eyeballs (camera, lidar, stereo) to its brain (behavior trees, subsumption) to its muscles (servos, BLDCs, hydraulic arms), plus perception algorithms, path planning, grippers, swarm behavior, safety, RL, and iconic robot archetypes.

Part of the **Workshop-DIY** visualizer family:
- 🤖 [robots-viz](https://github.com/abourdim/robots-viz) — robotics (you are here)
- 🛠️ [maker-viz](https://github.com/abourdim/maker-viz) — 17 sensors/motors
- 🚁 [drone-viz](https://github.com/abourdim/drone-viz) — 32 drone subsystems
- ⚡ [electro-viz](https://github.com/abourdim/electro-viz) — 70 electronics for kids

## Live demo

👉 **[abourdim.github.io/robots-viz](https://abourdim.github.io/robots-viz/)**

## What's inside — 62 visualizers in 11 categories

### ⭐ Top 5
| Viz | What you learn |
|---|---|
| [Forward Kinematics](forward-k.html) | 3 joint sliders → snake-like arm |
| [Inverse Kinematics](inverse-k.html) | Click a target, arm solves (elbow up/down) |
| [Behavior Tree](behavior-tree.html) | The NPC/robot decision pattern |
| [A\*](astar.html) | GPS for toddlers — open/closed set expanding |
| [SLAM + loop closure](slam.html) | Map yourself while lost — the "boing!" moment |

### Categories
- **Perception** (8): camera, Sobel, blob tracking, HSV, stereo depth, lidar, cliff, sound localization
- **Kinematics** (7): forward / inverse, diff-drive, mecanum, Ackermann, omni, pendulum
- **Navigation** (7): occupancy grid, SLAM, A\*, potential field, dead reckoning, Lévy, pure pursuit
- **Decision-making** (5): behavior tree, subsumption, FSM, bang-bang vs PID, e-stop
- **Actuators** (7): DC, stepper, servo anatomy, BLDC, hydraulic, McKibben, linear
- **Grippers** (5): parallel jaw, tendon, vacuum, soft, electromagnet
- **Multi-robot** (5): Boids, stigmergy, leader-follower, token arbitration, mesh
- **Safety** (4): charging dock, watchdog, light curtain, cobot force limit
- **Learning** (3): Q-learning, imitation, Ziegler-Nichols
- **Archetypes** (7): turtle, SCARA, hexapod, snake, fish, mobile manipulator, teleop
- **Craft & meta** (4): threads & fasteners, tolerance, URDF, ROS pub/sub

### Running gags
- 🧦 **The Sock** — recurs as failure mode (blocks chargers, occludes sensors)
- 🐱 **The Cat** — trips the light curtain, steals blobs
- 💨 **Magic smoke** — when you set dangerous values
- 🎓 **Tiny engineer cameos** — Rodney Brooks, Craig Reynolds, Seymour Papert, Deborah Gordon

## How to use

1. Open `index.html` or the live demo.
2. Pick any card from the 11-category grid.
3. **STEP** for one phase, **PLAY** for auto-loop.
4. Slider inputs change the scenario live.

## Architecture

Every viz is **one self-contained HTML file** using a ~200-line shared engine:

```js
MakerViz.create({
  vars:   { ... },
  phases: [ ... ],
  lines:  [ ... ],
  stage:  (state) => svgString,
  run:    (phase, state, ui) => { ... }
});
```

## Workshop-DIY template

Splash, bismillah header, 9 themes (Robot default), trilingual i18n (EN/FR/AR), activity log, easter eggs (Konami → retro CRT).

## Run locally

```bash
python -m http.server 8000
# http://localhost:8000
```

## License

MIT — see [LICENSE](LICENSE).
