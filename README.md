# Shadowblade Keep

**Shadowblade Keep** is a 16-bit dark-fantasy pixel-art action platformer built on HTML5 Canvas + Web Audio API with custom pixel-art sprite sheets, precision AABB hitbox/hurtbox physics, a 3-chapter storyline, a 2-phase boss encounter, and a built-in multi-sheet Asset Studio.

## Story Campaign

1. **Chapter I — Outer Battlements**: The Azure Ward shatters at moonrise. Guide **Kael, the Oathbound Sentinel**, across the outer ramparts and clear the Rift-born Shadow Slimes.
2. **Chapter II — Lantern Cloister**: Enter the storm-lit cloister against Armored Slimes and Void Wisp lantern mages. Slash incoming void bolts straight back to shatter the Sanctum Seal.
3. **Chapter III — Throne of the Dark Warden**: Confront **Lord Vaelor, the Dark Warden**, in a 2-phase boss duel inside the stained-glass Rift Throne Hall. Defeat him to relight the Azure Ward and unlock **Endless Keep Mode**.

## Controls

| Action | Keyboard | Touch / Mobile |
| --- | --- | --- |
| Move Left / Right | `A` / `D` or `←` / `→` | Pixel-art Left / Right medallions |
| Drop Through Platform | `S` or `↓` | — |
| Jump / Double Jump | `Space`, `W`, or `↑` | Winged-Boot Jump medallion |
| Cyan Sword Slash / Deflect | `J`, `Z`, `X`, or `Enter` | Crossed-Swords Slash medallion |
| Shadow Dash (with i-frames) | `Shift` or `K` | Lightning Dash medallion |
| Pause / Restart | `P` / `R` | HUD Pause / Reset buttons |

## Asset Pack Included

All sprite sheets, platforms, backgrounds, dialogue portraits, and arcade UI icons are pixel-aligned and inspectable inside the in-game **Assets (8)** tab:

- `assets/knight_spritesheet_clean.png` — 4x4 Hero Knight (Idle, Run, Jump, Cyan Slash)
- `assets/enemies_spritesheet_clean.png` — 4x4 Enemies & Magic FX (Shadow Slime, Armored Slime, Void Wisp, Void Orb & Burst)
- `assets/boss_spritesheet_clean.png` — 4x4 Lord Vaelor Boss (Idle, March, Crimson Cleave, Defeat)
- `assets/tileset_spritesheet_clean.png` — 4x4 Floor Bricks, Flickering Gargoyle Torches, Banners, Pillars & Loot
- `assets/floating_platform_clean.png` — Symmetrical Gothic Stone Rune Bridge
- `assets/ui_controls_sheet_clean.png` — 3x3 Arcade Controller Medallions, Ruby Hearts & Golden Crown
- `assets/castle_bg_clean.jpg` & `assets/throne_bg_clean.jpg` — Moonlit Castle Keep & Cursed Rift Throne Hall Backdrops

## Running Locally

Open `index.html` through any local static server (e.g. `python3 -m http.server 8080`) and visit `http://localhost:8080`.

## License

MIT License.
