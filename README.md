# R.E.M.

A 2D platformer made with **Godot 4**.

> *How Much Could a "Dream" Affect You?*

## Story

Edgar is a high school student with an extreme case of laziness. On an ordinary stormy afternoon, his teacher gives the class a free period. Taking advantage of the opportunity, our protagonist falls asleep at his desk. Little did Edgar know that he was about to experience one of the most vivid events of his life.

Survive a fantasy world shaped by your own imagination and memories, where you must find a way to wake up. Dodge enemies and fight your way through the different environments your mind creates... or does it? Discover chests and collect items that will help you uncover the secrets of this world, as fantastical as it is dangerous. Stay sharp, because you wouldn't want to be trapped here forever...

## How to Play

| Action | Key |
|---|---|
| Move | Left / Right arrow keys |
| Jump | Up arrow, Space or Enter |
| Crouch | Down arrow |
| Throw the boomerang | `0` |

- Dodge enemies and traps throughout the levels.
- Open chests and collect items that help you uncover the secrets of this world.
- Reach the goal of each level to move forward.
- A final boss waits at the end. You can hit it with the boomerang, but it takes more damage while it is stunned.

## Levels

1. Prologue
2. Level 1: Forest
3. Level 2: Cave
4. Level 3: Snow
5. Level Further: The Afterlife, with the final boss

## Installation

### Option 1: Play in your browser

Play directly from the game's itch.io page https://miguel325.itch.io/remfazj . Click inside the game window so the audio can start.

### Option 2: Open the project in Godot

1. Download and install **Godot 4.7** from [godotengine.org](https://godotengine.org/download).
2. Download this repository (**Code → Download ZIP**) and unzip it, or clone it:
   ```bash
   git clone https://github.com/YOUR-USERNAME/JUEGO-REM.git
   ```
3. Open Godot, click **Import**, and select the `project.godot` file.
4. Wait for Godot to import the assets the first time.
5. Press **F5** to run the game.

### Export to the web

1. In Godot, go to **Project → Export** and choose the **Web** preset.
2. Install the export templates from **Manage Export Templates** (you need the **Web Single-threaded build**).
3. Click **Export Project** using the path `Exports/index.html`.
4. Compress all the generated files into a `.zip`, with `index.html` at the root.

## Project Structure

```
Audio/      Music and sound effects
Escenas/    Main menu, levels and characters (scenes)
Scripts/    Game code (GDScript)
Sprites/    Images for the player, enemies, backgrounds, menu and objects
```

## Tech

- Engine: Godot 4.7
- Language: GDScript
- Renderer: GL Compatibility

### Assets & Resources

Special thanks to Essssam for the [Rocky Roads Asset Pack](https://essssam.itch.io/rocky-roads), which helped us bring the world of R.E.M. to life.

**Original art by the R.E.M. team:**
Everything listed below was created by us:
- Menu, logo, buttons, and classroom cutscene
- Level backgrounds (forest, cave, and final boss)
- Protagonist sprites and animations, and the boomerang
- Enemies: Cartuchera, Scissors, Paper, Pencil, Eraser, Jumping Eraser, and Fusion
- Final boss and all of its attacks
- Objects and UI elements (crayon, final thank-you screen)

### AI Usage

We used artificial intelligence as support for the code, only in a few parts where we got stuck. The design, art, and ideas of the game are the work of the team.

<img width="1280" height="800" alt="WhatsApp Image 2026-12-04 at 18 36 06" src="https://github.com/user-attachments/assets/1bd2aea4-0efc-466f-9536-17c873ba1bc2" />

<img width="1280" height="800" alt="WhatsApp Image 2026-12-04 at 18 38 04" src="https://github.com/user-attachments/assets/582a38db-aa98-4e86-b36c-7a406b14f695" />

