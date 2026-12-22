# The Hallow Harvest 

A 2D top-down survival and narrative-driven game built in **Unity**, inspired by *The Hunger Games*.

##  Concept & Story
Set in a former district, The Hallow Harvest places the player inside a hostile arena where survival depends on scavenging during the day and hiding or fighting at night. As the player explores the ruins, they uncover a secret: the biomechanical monsters hunting them after dark are actually former contestants from past editions, recycled by the Creators for entertainment.

##  How the Game Works
- **Day & Night Cycle:** During the day, players explore the map to scavenge supplies and journals. At night, darkness takes over and visibility is restricted to a narrow light mask around the character, dramatically raising the tension.
- **Chronological Journal System:** Scattered parchment scrolls act as universal lore containers (4 total, tracked with a live counter). Regardless of the order in which they are discovered on the map, the journal entries are delivered strictly in chronological order—from survival tips to the truth behind the arena. Opening a journal sets `Time.timeScale = 0`, freezing the game world so the player can read safely.
- **Health, Energy & Combat:**
  - Health decreases when taking damage, while energy drains realistically with movement and exertion.
  - Combat supports bare-handed attacks (fists) as well as weapons (knife, gun).
  - **Weapon Durability:** Durability decreases only when an attack actually connects with a target, never on missed swings.
- **Inventory & Consumables:** A 5-slot quick-access hotbar lets players pick up, drop, and use items. Food and medicine automatically restore energy or health when consumed and are removed from the slot afterward.
- **Game Loop:** Includes a main menu, pause screen, Game Over screen with restart functionality, and a Victory screen upon completing the objective.

## 🎮 Controls
| Action | Input |
| :--- | :--- |
| Move | `W` `A` `S` `D` / Arrow Keys |
| Attack | Left Click |
| Use Consumable | Right Click |
| Pick Up Item | `E` |
| Drop Item | `Q` |
| Switch Hotbar Slot | `1`–`5` or Mouse Scroll Wheel |
| Pause / Resume | `Escape` |

##  Technical Implementation
- **World & Physics:** The 2D environment is built using layered **Unity Tilemaps** (ground, obstacles, vegetation) with a **Composite Collider 2D** to optimize physics calculations and ensure smooth movement.
- **Enemy AI:** Enemies use a **Finite State Machine (FSM)** to switch between patrolling and chasing the player.
- **Procedural UI Textures:** Custom internal editor scripts use a **Perlin Noise** algorithm to procedurally generate the rusty, metallic textures for the health and energy bars directly inside the engine.
- **UI & Input Handling:** Canvas raycast and scaling configurations were tuned to ensure reliable hotbar selection and properly proportioned world sprites.
- **Game Manager:** A centralized controller handles global game states (Main Menu, Playing, Paused, Victory, Game Over) and scene restarts.
- **Audio Manager:** A centralized audio system manages footsteps, combat hits, item interactions, and tense night-time ambience.

##  Tech Stack
- **Engine:** Unity (2D)
- **Languages:** C#, ShaderLab, HLSL
