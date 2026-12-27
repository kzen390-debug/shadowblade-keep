# Changelog

## [v1.0.0] — 2026-12-28

### Added
- **3-Chapter Story Campaign**: Chapter I (Outer Battlements), Chapter II (Lantern Cloister), and Chapter III (Throne Hall of Lord Vaelor) with pixel-art portrait dialogue cutscenes (`Kael`, `Sera`, `Lord Vaelor`) and **Endless Keep Mode** unlock upon completion.
- **2-Phase Boss Fight (Lord Vaelor, Dark Warden)**: Phase I Armored March & telegraphed Crimson Cleave; Phase II Rift Awakened (<50% HP) with Crimson Rift Orb Fans and faster lunge cleaves.
- **Complete 8-Sheet Custom Pixel-Art Asset Pack**: Hero Knight 4x4, Enemies & Magic FX 4x4, Dark Warden Boss 4x4, Tileset & Pickups 4x4, Symmetrical Gothic Stone Rune Bridge, 3x3 Pixel-Art Arcade Controller & HUD Icons, 2x2 Dialogue Portraits & Title Crest, and 2 16:9 Backdrops (Moonlit Castle Keep & Cursed Rift Throne Hall).
- **Synthesized Gothic Chiptune Audio**: Web Audio API D-minor arpeggio BGM (shifts to intense boss theme during Lord Vaelor's fight) + retro combat SFX with independent BGM/SFX toggles.
- **Built-in Multi-Sheet Asset Studio**: Inspect all 8 asset sheets with grid overlays, live FPS animation preview, X-flip, and one-click PNG/JPG export.

### Fixed
- **Precision AABB Collision Engine**: Separated tight player torso hurtbox (`28x58`) from generous cyan sword slash hitbox (`98x84`), aligned one-way floating platform landing flush with stone walkways, added `S`/`ArrowDown` platform drop-through, and added crimson ground telegraph before boss cleaves.
- **Floating Platform Geometry**: Replaced stretched modular platform tiles with a symmetrical 440x113 gothic stone rune bridge rendered at exact natural aspect ratio.
- **Mobile Arcade Controller**: Replaced placeholder CSS buttons with custom riveted pixel-art medallion buttons and eliminated mobile horizontal overflow.
- **Hero Run Cycle**: Locked the silver sword steadily in Kael's front hand across all 4 run frames with uniform horizontal alignment and passing-frame bounce.
