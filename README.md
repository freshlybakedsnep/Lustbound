# Lustbound

A 2D Godot prototype that takes Feeding Frenzy and adds a charm-and-hunt twist. Play as a succubus who lowers her prey's guard before feeding on them, while hostile NPCs hunt you back.

![Godot](https://img.shields.io/badge/Godot-4.6-478CBF?logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/GDScript-355570?logo=godotengine&logoColor=white)

> This is a student project built for CMSC 197 - GDD.

## 🎮 Controls

| Action | Input |
|---|---|
| Move toward the cursor | Hold Left Click |
| Charm aura (lowers nearby NPC guard) | Hold `Space` |
| Start / stop feeding on a nearby NPC | Press `F` |

> You can’t move while feeding, or while the cursor is very close to the player

## 📸 Gameplay

<img src=".media/track.gif" width="400" alt="Track" />
<img src=".media/aura.gif" width="400" alt="Aura" />
<img src=".media/flee.gif" width="400" alt="Flee" />
<img src=".media/feed.gif" width="400" alt="Feed" />
<img src=".media/demon.gif" width="400" alt="Demon" />
<img src=".media/death.gif" width="400" alt="Dead" />

## 🎯 Features
- NPC states for wandering, following, fleeing, struggling and leaving.
- Guard levels from charmed to terrified, which change how NPCs react and how fast they drain.
- Hostile NPCs that chase and attack the player.
- A temporary Lustful mode after draining a target, with faster movement and feeding.
- Lives with short iframes after being hit.
- Camera that shifts toward the mouse.

## 🛠 Running the Project
1. Install Godot 4.6.
2. Clone the repository:
   `git clone https://github.com/freshlybakedsnep/Lustbound.git`
3. Import `project.godot` in Godot.
4. Press `F5` or `Run`.

## 📂 Project Structure
```text
assets/        Sprites, audio and map art
scenes/        Player, NPC, popup, UI and stage scenes with their scripts
scripts/       Camera and state machine base classes
.media/        README GIFs
```

## 🐞 Known Issues
- The starving mechanic is unfinished and does not trigger during normal play.
- Lustful mode is inaccurate: may last indefinitely or not trigger at all.
- Game over is based on lives running out, not lifeforce reaching zero.
- Bugged NPC AI - aggressive chasing and faulty pathing caused by collisions.
- Feeding does not heal or extend playtime, lifeforce is a numeric score stat.

## 👨‍💻 Contributors
- [`@freshlybakedsnep`](https://github.com/freshlybakedsnep) (formerly `G4l3S`): NPC behavior and states, hostile NPC, player movement and camera, title screen and replay, some assets
- [`@CL4-Bisk`](https://github.com/CL4-Bisk): NPC spawning, player levels, starvation, menus, audio

---
### 📄 Asset and License Notice
> This is a non-commercial student project. It includes third-party visuals and audio that belong to their respective owners. Do not assume the assets are free to reuse. No open-source license file is included.