# Cursed Clash

**A browser-based 2D pixel-art anime fighting game featuring intense boss battles, cinematic abilities, advanced combat mechanics, and challenging AI opponents.**

Play as the **Limitless Sorcerer** and face the **Cursed King**, who can transform into powerful shikigami throughout the battle. Master devastating techniques, build combos, overcome enemy adaptations, and survive increasingly difficult encounters.

## Features

- **Pixel-Art Combat:** Original procedurally generated characters, animations, effects, and environments.
- **Advanced Combat System:** Ground combos, aerial combos, launchers, super jumps, cancels, and knockdowns.
- **Powerful Abilities:** Blue, Red, Blue Spheres, Max Red, Max Blue, Polarized Light, and more.
- **Domain Expansions:** Infinite Void, Malevolent Shrine, and interactive domain clashes.
- **Intelligent Boss AI:** Opponents react, block, punish mistakes, and adapt to repeated attacks.
- **Boss Transformations:** Fight the Cursed King and his shikigami forms.
- **Impossible Difficulty:** Face the Ascended King in an additional final encounter.
- **Training Mode:** Guided lessons and customizable practice against different opponents.
- **Animation Gallery:** Explore character animations.
- **Cinematic Effects:** Screen shake, slow motion, impact frames, camera movement, and ultimate attack sequences.
- **Customizable Settings:** Remappable controls, difficulty, volume, screen effects, and more.

## Gameplay

### Combat

Cursed Clash features a combo-based combat system inspired by traditional fighting games.

- Chain basic attacks together.
- Launch enemies into the air.
- Follow airborne opponents with super jumps.
- Extend combos using special abilities.
- Perform aerial attack strings.
- Use dash invulnerability to avoid incoming attacks.
- Break through enemy defenses with carefully timed attacks.

### Abilities

| Ability | Description |
|---|---|
| Blue | Attracts opponents toward you. |
| Red | Powerful repulsive attack. |
| Blue Spheres | Creates multiple attraction spheres. |
| Lapse Crush | Launches and crushes the opponent. |
| Max Red | Powerful projectile that can be recalled. |
| Max Blue | High-energy ultimate attack. |
| Polarized Light | Devastating maximum-energy technique. |
| Infinite Void | Traps opponents in a domain expansion. |
| Hollow Nuke | Extremely powerful finishing technique. |

### Boss Encounters

The Cursed King is the primary opponent. Throughout the battle, he can summon and transform into different shikigami forms.

| Boss | Combat Style |
|---|---|
| Cursed King | Slashes, devastating techniques, and domain expansions. |
| Divine Adaptation | Heavy attacks and progressive resistance to repeated abilities. |
| Thunder Beast | Fast attacks, lightning abilities, and area control. |
| Ascended King | Final boss encounter exclusive to Impossible difficulty. |

Defeating a shikigami sends the Cursed King back into battle. Only defeating the King himself completes the encounter.

### Difficulty Modes

- **Easy:** More forgiving boss reactions and reduced damage.
- **Normal:** Standard combat experience.
- **Hard:** More aggressive opponents and faster reactions.
- **Impossible:** Enhanced bosses followed by the Ascended King.

## Controls

| Action | Default Key |
|---|---|
| Move Left / Right | A / D |
| Jump / Double Jump | W |
| Crouch | S |
| Basic Attack | Left Mouse Button / J |
| Dash | Space |
| Block | Shift |
| Blue | Q |
| Red | E |
| Blue Spheres | R |
| Lapse Crush | F |
| Max Red | Z |
| Max Blue | X |
| Polarized Light | C |
| Infinite Void | V |
| Hollow Nuke | G |
| Pause | Escape / P |

Controls can be remapped through **Settings → Key Bindings**.

## Getting Started

Cursed Clash does not require a build process or runtime dependencies.

### Option 1: Download and Play

1. Download the latest project ZIP.
2. Extract the ZIP file.
3. Open the extracted `CursedClash` folder.
4. Double-click `index.html`.
5. Play using Chrome, Edge, or Firefox.

**Important:** Do not open `index.html` from inside the ZIP preview. Extract the entire folder first. Keep `index.html` alongside the `src` directory.

### Option 2: Run a Local Server

Requirements:
- Node.js
- npm

Clone the repository:

\`\`\`bash
git clone YOUR_REPOSITORY_URL
cd CursedClash
npm start
\`\`\`

Open:

\`\`\`
http://localhost:8080
\`\`\`

### Option 3: GitHub Pages

Cursed Clash can also be hosted using GitHub Pages.

1. Upload the project to a GitHub repository.
2. Open repository Settings.
3. Navigate to Pages.
4. Select Deploy from a branch.
5. Choose the `main` branch and `/ (root)` directory.
6. Save your settings.

The game will be accessible through your GitHub Pages URL.

## Project Architecture

Cursed Clash uses a modular JavaScript architecture with separate systems for gameplay, rendering, combat, characters, and effects.

\`\`\`text
CursedClash/
├── index.html
├── src/
│   ├── art/           # Procedural pixel art
│   ├── characters/    # Player and boss characters
│   ├── combat/        # Combat and ability systems
│   ├── config/        # Game and combat configuration
│   ├── core/          # Engine, input, audio, settings
│   ├── effects/       # Particles and cinematic effects
│   ├── environment/   # Arena and environment
│   ├── scenes/        # Menus, battles, training, gallery
│   ├── ui/            # HUD, menus, tutorials
│   └── main.js
├── tests/
│   ├── node/          # Headless gameplay tests
│   └── browser/       # Browser-based tests
├── tools/
├── docs/
├── CHANGELOG.md
└── LICENSE
\`\`\`

### Technical Details

- **Language:** JavaScript
- **Rendering:** HTML5 Canvas
- **Audio:** Web Audio API
- **Architecture:** Modular JavaScript
- **Simulation:** Fixed-timestep 60 FPS engine
- **Resolution:** 960 × 540 display with a 480 × 270 internal rendering buffer.
- **Storage:** Browser localStorage
- **Browser Compatibility:** Chrome, Edge, and Firefox.

### Procedural Generation

One of the central design features of Cursed Clash is its procedural art and audio systems.

Character sprites, animations, visual effects, backgrounds, and audio are generated through JavaScript rather than relying on imported image and audio assets.

This allows the game to remain lightweight and self-contained.

## Development and Testing

Cursed Clash includes automated gameplay tests and browser testing tools.

Run the Node.js test suite:

\`\`\`bash
npm test
\`\`\`

Install Playwright for browser testing:

\`\`\`bash
npm install
npx playwright install chromium
\`\`\`

Run browser tests:

\`\`\`bash
npm run test:browser
\`\`\`

Run performance tests:

\`\`\`bash
npm run test:perf
\`\`\`

### Game Balancing

Combat values are centralized in:

\`\`\`text
src/config/combatConfig.js
\`\`\`

This file contains configurable values for:

- Character health and movement.
- Attack damage and hitboxes.
- Ability costs and cooldowns.
- Boss AI behavior.
- Difficulty scaling.
- Domain clashes.
- Adaptation mechanics.
- Combo scaling.

Generate a balance report:

\`\`\`bash
npm run balance
\`\`\`

## Known Limitations

- Desktop keyboard and mouse controls only.
- No multiplayer or PvP functionality.
- Only one playable character.
- Game settings are stored locally in the browser.
- Training-specific keyboard shortcuts cannot currently be remapped.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.

## Disclaimer

Cursed Clash is an unofficial, non-commercial fan project. It is not affiliated with, endorsed by, or associated with any anime publisher or rights holder.

All visual and audio assets are procedurally generated and original to this project.

---

**Cursed Clash — Master the techniques. Survive the domains. Defeat the King.**
