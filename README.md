# Orbital Escape

A fast, reaction-based 2D endless runner in an abstract neon style. You are a small particle circling a set of orbits, jumping between them and slipping through gaps to escape being devoured. Every run is generated, so no two are the same.

Built solo in **Unity 6** with C#.

**Status:** in development. There's no public build yet.

<!-- TODO: add a gameplay GIF here, e.g. docs/gameplay.gif -->

## Gameplay

- **Orbits.** The player runs along ring-shaped orbits and can move clockwise or counter-clockwise at any moment.
- **Jumping.** A jump carries the player to the opposite orbit. Jumping through a **rift**, a gap in an orbit, takes the player on to the next orbit, and each new orbit scores a point.
- **Obstacles:**
  - **spikes**, which end the run on contact;
  - **impulse traps**, which force a jump;
  - **laser gates**, which cycle through idle, charging and active states;
  - **gravity wells**, which speed the player up or slow them down.
- **Five difficulties:** Easy, Medium, Hard, Impossible and Nightmare. Each has its own obstacle patterns, speed and colour palette.
- **Progression within a run.** Speed grows with the score, and the colour palette shifts as the score climbs. The best score is saved.

### Controls

| Key | Action |
|---|---|
| `A` / `D` | Move counter-clockwise / clockwise |
| `Space` | Jump to the opposite orbit |
| `R` | Restart the run |

## Technical highlights

### Architecture
- Dependency injection with **Zenject**: one installer per scene (Launcher, MainMenu, Gameplay, Gameplay UI), with services behind interfaces.
- An **event-driven** core. Gameplay systems raise events such as `PlayerJumpedEvent` or `PlayerDiedEvent` instead of calling each other directly.
- The **command pattern** for input. Key bindings map to commands, and an input gate blocks input during transitions.
- **Factories and object pooling** for obstacles.
- A save system built from JSON data sections (Newtonsoft.Json), stored in `PlayerPrefs`.

### Procedural level generation
- Levels are built from **authored obstacle patterns** that are picked by **weighted random selection**.
- Each difficulty has its own pattern library and **orbit-index stages**. New patterns are introduced gradually as the player gets further.
- Separate generation passes handle each obstacle type, guided by placement rules.
- A rejection log records why a candidate pattern was skipped, which makes tuning easier.

### Editor tools
- **Pattern Probabilities window** (`Orbital Escape > Generation > Pattern Probabilities`): shows how likely each pattern is per difficulty and stage.
- A custom obstacle-pattern inspector and property drawers.
- A scene bootstrapper: pressing Play in any scene starts the game from the Launcher scene.
- An audio preview utility and a custom shader GUI.

### Visuals and audio
- A **palette system** that recolours sprites, particles, trails, UI and fonts by difficulty and score.
- A custom radial-gradient sprite shader, URP 2D post-processing, and custom **Cinemachine** camera controllers that keep the active orbit and upcoming obstacles in view.
- An **event-driven audio layer**. Gameplay never touches `AudioSource` directly: events are mapped to sound effects and music by scene audio controllers, and one global `AudioService` plays them. Each difficulty has its own music.

### Debugging and performance
- An in-game **cheat panel** that shows difficulty, speed and obstacle-pool state, and runs debug commands (add score, clear obstacles, jump to a given orbit).
- A **resource profiler** that tracks CPU, GPU, memory and frame time.

## Tech stack

| | |
|---|---|
| Engine | Unity 6 (6000.2.8f1), Universal Render Pipeline (2D) |
| Language | C# |
| Libraries | Zenject, UniTask, DOTween, Cinemachine, Input System, Newtonsoft.Json |

## Project structure

```text
Assets/
├── Scripts/
│   ├── Core/
│   │   ├── Orbits/       # orbits, obstacles and procedural generation
│   │   ├── Movement/     # player movement, jumps, camera controllers
│   │   ├── Visuals/      # palettes, animations, visual effects
│   │   ├── Audio/        # audio service and controllers
│   │   ├── Input/        # commands, key bindings, input gate
│   │   ├── Difficulty/   # difficulty selection and profiles
│   │   ├── Cheats/       # in-game debug panel
│   │   ├── Profiling/    # CPU / GPU / memory / frame-time profiler
│   │   └── ...           # events, factories, pooling, score, pause, UI
│   ├── Injection/        # Zenject installers
│   ├── Data/             # save system
│   └── UI/               # MVC windows
├── Editor/               # custom editor tools
├── Documentation/        # design and system manuals
└── Scenes/               # Launcher, MainMenu, Gameplay
```

## Running the project

1. Install **Unity 6000.2.8f1**. A newer Unity 6 version will probably also work.
2. Clone the repository and open it in Unity Hub.
3. Press **Play** in any scene. The editor bootstrapper always starts from `Assets/Scenes/Launcher.unity`.

## Documentation

Manuals for the more involved systems are in [`Assets/Documentation`](Assets/Documentation):

- [Audio system](Assets/Documentation/AudioSystem.md)
- [Pattern generation weights](Assets/Documentation/PatternGenerationWeights.md)
- [Easy pattern progression](Assets/Documentation/EasyPatternProgression.md)

## License

© 2025–2026 Dmytro Alieksieiev. All rights reserved. The source is public for viewing only.

Third-party libraries included in the project (Zenject, DOTween) remain under their own licenses.
