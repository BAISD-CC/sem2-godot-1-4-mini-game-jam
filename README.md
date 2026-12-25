# Project 1-4: Mini Game Jam

Your starter project for the game jam. It's a blank Godot project: the window size, art, sounds and fonts are ready, but there are no scenes or scripts.

## Open it

1. Clone this repo to your computer.
2. Open Godot 4.7.1 and click **Import**.
3. Choose the `project.godot` file in this folder.
4. Name your game: Project > Project Settings > Application > Config > Name. Do this before you add saving, because the save folder uses this name.

## Rules

- Make a new game that fits our class theme.
- You may copy scripts and scenes from your own Projects 1-1, 1-2 and 1-3. Copy the art they use too, and add their Input Map actions again.
- Fill in `SCOPE.md` on day 1, and get it approved before you build.
- Write what testers tell you in `FEEDBACK.md`.

## Done when (50 points)

- [ ] **Core game** (14): Playable, fits the theme and has a clear way to win or lose
- [ ] **Autoload** (5): An autoload keeps game state across scenes
- [ ] **Custom resource** (5): Game data is stored in a custom resource
- [ ] **Saving and loading** (6): High score or progress saves and loads after a restart
- [ ] **Menus** (5): Main menu, pause and game over screens
- [ ] **Polish and feedback** (6): Has sound or visual effects, and FEEDBACK.md shows a problem a tester found and the fix
- [ ] **Exported build** (5): Windows build runs outside Godot
- [ ] **Submission** (4): Final commit pushed to the repo by the end of showcase day

The full rubric is on the assignment in Canvas.

## Commit every day

Save everything in Godot (Ctrl+S), commit with the day's message, then push. Check that the commit shows up in your repo.

| Day | Topic | Commit message |
| --- | --- | --- |
| 1 | Scope and Autoloads | Scope list; GameManager keeps the score between scenes |
| 2 | Build Day 1 | Core mechanic works |
| 3 | Custom Resources | Game settings moved into a custom resource |
| 4 | Build Day 2 | Game can be won or lost |
| 5 | Saving and Loading | High score saves and loads |
| 6 | Build Day 3 | Midpoint playtest: fixed the top problem |
| 7 | Menus and Exporting | Main menu, pause menu and game over; first export |
| 8 | Build Day 4 | All musts done; sound and effects added |
| 9 | Feature Freeze | Feature freeze: bugs fixed |
| 10 | Showcase | Final build |

## What's in here

| Folder or file | What it's for |
| --- | --- |
| `SCOPE.md` | Your must, should and could list |
| `FEEDBACK.md` | What testers said, and what you changed |
| `assets/shapes/` | Ball and paddles from Paddle Rally |
| `assets/space/` | Ship, asteroids, bullet and background from Asteroid Field |
| `assets/pixel/` | Pixel art tiles (18 x 18) and characters (24 x 24) from Platformer |
| `assets/sounds/`, `assets/fonts/` | Sounds and fonts from all the games |
| `scenes/`, `scripts/`, `data/` | You'll make these folders |

## Using the pixel art?

Change these in Project > Project Settings (turn on Advanced Settings), so it looks sharp and big enough:

- Display > Window > Viewport Width **640** and Viewport Height **360**
- Display > Window > Window Width Override **1280** and Window Height Override **720**
- Rendering > Textures > Default Texture Filter: **Nearest**

Godot also makes files ending in `.import` and `.uid`. Commit those too. The `build/` folder with your exported game isn't committed, because it's too big for GitHub.

## Credits

Art, sounds and fonts by Kenney (www.kenney.nl), public domain. See `assets/KENNEY_LICENSE.txt`.
