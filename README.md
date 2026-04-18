<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&height=220&color=0:f5c2e7,25:cba6f7,50:b4befe,75:89dceb,100:f38ba8&text=Nakama&fontSize=60&fontColor=11111b&desc=co-op%20your%20way%20through%20the%20vaporwave&descSize=18&descAlignY=62&descAlign=50&fontAlignY=38&animation=fadeIn&fontAlign=50)

![Unity](https://img.shields.io/badge/Unity-2022.3.1f1-000000?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS%20%7C%20Windows%20%7C%20WebGL-89dceb)

</div>

---

A **2D cooperative platformer** where two players share one keyboard, each navigating a different vaporwave environment — one in a neon-lit city, the other in a warped cave. Activate buttons, disable traps, and reach the teleporters together to progress through increasingly challenging levels.

## Overview

- **Local co-op** — two players, one keyboard, two parallel worlds
- **Cooperative puzzles** — buttons, platforms, and traps linked across environments via XOR logic
- **In-game terminal** — Tab opens a CLI with commands like `help nakama`, `cd level2`, `game credit`
- **Boss encounters** — defeat both bosses simultaneously to win
- **Retro pixel-art** — vaporwave palette with assets from ANSIMUZ and others
- **Original soundtrack** — music by NIHILORE, SFX including the classic Wilhelm scream

## Architecture

```
 ┌──────────────────────────────────────────────────┐
 │                  Unity Engine                     │
 ├────────────────────────┬─────────────────────────┤
 │    City Environment    │    Cave Environment     │  split-screen worlds
 ├───────┬────────────────┼───────┬─────────────────┤
 │Player │ Turrets/Crabs  │Player │ Turrets/Crabs   │  entities
 ├───────┴────────────────┴───────┴─────────────────┤
 │  Buttons ←→ Activation ←→ Platforms / Lasers     │  cooperative mechanics
 ├──────────────────────────────────────────────────┤
 │  GameController · Terminal · SceneManager · HUD  │  systems
 └──────────────────────────────────────────────────┘
```

Key patterns:
- **Component composition** — Player entities combine `Player`, `Health`, `Weapon`, `Spawner`, and `Animator` MonoBehaviours
- **Singleton audio** — `GameMusicScript` uses `DontDestroyOnLoad` to persist music across scenes
- **Follow AI** — enemies raycast for players, patrol on timeout
- **Teleport sync** — both players must stand on teleporters simultaneously for 1 second to advance

## Structure

```
nakama/
├── Nakama/                     # Unity project root
│   ├── Assets/
│   │   ├── Animations/         # Animator controllers & clips
│   │   ├── Audios/             # Music + SFX
│   │   ├── External Assets/    # Third-party asset packs
│   │   ├── Levels/             # Scene files (Menu, Level 1–5, Arene, Game Over)
│   │   ├── Palettes/           # Tile palettes
│   │   ├── Prefabs/            # Reusable game objects
│   │   ├── Scripts/            # C# game logic (~24 scripts)
│   │   │   ├── System/         # GameController, Terminal, LevelController
│   │   │   ├── Player.cs       # Player state & input
│   │   │   ├── Health.cs       # Damage & death
│   │   │   ├── Weapon.cs       # Shooting mechanics
│   │   │   ├── Boss.cs         # Boss AI
│   │   │   ├── Teleport.cs     # Level transition logic
│   │   │   └── ...
│   │   └── Sprites/            # UI sprites & icons
│   ├── Packages/               # Unity package manifest
│   └── ProjectSettings/        # Editor & build settings
└── website/                    # Static landing page
    └── nakama/
        ├── index.html          # Download portal (French)
        ├── style.css           # Vaporwave-themed CSS
        └── builds/             # Prebuilt game archives (Git LFS)
```

<details>
<summary>Scene build order</summary>

| Index | Scene |
|-------|-------|
| 0 | Menu |
| 1 | Level 1 |
| 2 | Level 2 |
| 3 | Level 3 |
| 4 | Level 4 |
| 5 | Level Arene |
| 6 | Game Over |

</details>

## Getting Started

### Prerequisites

- **Unity 2022.3.1f1** (LTS) — install via [Unity Hub](https://unity.com/download)

### Open the project

1. Clone the repository
   ```bash
   git clone https://github.com/wagou/nakama.git
   ```
2. Open Unity Hub → **Add** → select the `Nakama/` folder
3. Open scene `Assets/Levels/Menu.unity`
4. Press **Play**

### Build

**File → Build Settings** → select target platform → **Build**

Prebuilt binaries are also available under `website/nakama/builds/` (Linux, macOS, Windows).

## Controls

Two players share one keyboard:

| Action | Player 1 (City) | Player 2 (Cave) |
|--------|-----------------|-----------------|
| Move right | `D` | `→` |
| Move left | `Q` | `←` |
| Jump / Climb | `Z` | `↑` |
| Crouch | `S` | `↓` |
| Run | `Left Shift` | `Right Shift` |
| Interact | `E` | `Right Alt` |
| Shoot | `A` | `+` (numpad) |
| Terminal | `Tab` | `Tab` |

## Quick Reference

| Action | Method |
|--------|--------|
| Open project | Unity Hub → Add → `Nakama/` folder |
| Run | Play `Assets/Levels/Menu.unity` |
| Build | File → Build Settings → target platform → Build |
| Download builds | `website/nakama/builds/` |

## Credits

Built at **UTC** (Université de Technologie de Compiègne) for IC06.

| Role | Name |
|------|------|
| Developer | Pierre Romon (Wagou) |
| Developer | Alexandre Touzeau |
| Developer | Edmond Giraud (Kiks) |

Assets: [ANSIMUZ](https://ansimuz.itch.io/) (Warped City & Caves), NIHILORE (soundtrack), TEMPLATED (website template).
