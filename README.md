# PhysicsBrawler
# Physics Brawler

**Chaotic, physics-driven 1–4 player brawler built in Unity — local couch versus, AI bots, and 60Hz online multiplayer.**

## Featured Mode: City Brawl (Alpha 3.0)

Take the fight to the streets in **City Brawl** with 10 distinct fighters, procedural IK combat, throwable street props, live combat feed, and three competitive game modes:

- **Free For All (FFA)** — Unlimited respawns. First fighter to reach the KO target wins.
- **Last Man Standing** — Stock-based survival (`1–5` lives). Lose all lives and spectate—with a shrinking **Sudden Death** ring in the final seconds.
- **King of the Plaza** — Battle over a moving neon capture zone (`+2 pts/sec` solo, `CONTESTED` when rivals contest) with bonus points for clearing enemies out of the ring.

## Key Features

- **10 Playable Characters** with tuned speed, power, weight, and jump stats.
- **Responsive Combat:** 3-hit punch combos, kicks, airborne dropkicks, block (`Q`), and quickstep dodges (`Alt / C`) with i-frames.
- **Throwable Street Props:** Pick up trash cans (`G / V`) overhead and hurl them into opponents for heavy knockback.
- **Live Hit Feed & MVP Awards:** Real-time KO/combo feed, floating damage numbers, combo meter, Victory fireworks, and post-match **MVP Street Titles**.
- **60Hz Online Multiplayer:** Built on Unity Netcode for GameObjects with client-side prediction, velocity-integrated smoothing, and AI bot backfill (`Chill`, `Scrappy`, `Savage`).
- **Built-in Auto-Updater:** Players automatically check `version.json` on the Main Menu, verify SHA-256, and patch in-place.

## Controls

| Action | Keyboard / Mouse | Gamepad |
| :--- | :--- | :--- |
| Move / Sprint | `WASD` / `Shift` | Left Stick / `RT` |
| Jump | `Space` | `A` / South |
| Quickstep Dodge | `Left Alt` / `C` | `LB` |
| Punch / Kick | `LMB` (`J`) / `RMB` (`K`) | `X` / `Y` |
| Block | `Q` / `Left Ctrl` | `LT` |
| Grab / Throw Prop | `G` / `V` | `RB` |
| Emote Wheel | Hold `B` | `D-Pad Up` |
| Scoreboard / Pause | `Tab` / `Esc` | `Select` / `Start` |

## Publishing Updates (Developers)

1. Open **`Tools > City Brawl > Update Publisher`** in the Unity Editor.
2. Set your **Client Manifest URL** (e.g. `https://github.com/<USER>/<REPO>/releases/latest/download/version.json`).
3. Click **`Build Windows x64 + Package Update`** to generate `Builds/Updates/PhysicsBrawler_bXXX.zip` and `version.json`.
4. Upload both files to your GitHub Release—players' games will automatically detect and install the update on launch.
