# Changelog

All notable changes to **Shadowblade Keep** are documented in this file.

## [1.1.0] - 2026-12-27

### Added
- **Enemy Pack #2 (`enemies2_spritesheet_clean.png`)**:
  - **Skeleton Archer** — ranged enemy firing deflectable Bone Arrows.
  - **Stone Gargoyle** — airborne predator performing telegraphed diagonal swoop dives.
  - **Phantom Reaper** — gliding wraith with high-speed scythe pursuit.
- **Traps, Shrines & Interactive Dungeon Props (`traps_shrines_spritesheet_clean.png`)**:
  - **Retractable Iron Floor Spikes** — rhythmic dormant/telegraph/active hazard cycle with tight AABB hitboxes.
  - **Checkpoint Rune Shrines** — ignite on contact to restore +1 HP and award +100 score.
  - **Destructible Supply Crates** — slash to break open health potions or gems.
  - **Explosive Rift Barrels** — slash to trigger a 145px AoE Rift Blast damaging nearby enemies and Lord Vaelor.
- **Android APK Packaging Pipeline**:
  - Added `package.json`, `capacitor.config.json`, 1024x1024 launcher icon (`resources/icon.png`), and `.github/workflows/build-android-apk.yml` for automated cloud Debug and Signed Release `.apk` builds via CapacitorJS + GitHub Actions.
- **Asset Studio (11 Sheets)**: Expanded inspector and downloadable asset browser to 11 sheets (24 exported files).

### Improved
- **60 Hz Fixed-Timestep Physics Accumulator**: Deterministic physics across 60Hz/90Hz/120Hz displays with `dt` clamping.
- **Mobile Background Lifecycle**: Automatic pause and high-score persistence on tab/app backgrounding to prevent battery drain and state loss.

## [1.0.0] - 2026-12-27

### Added
- Initial playable 3-chapter story campaign with 2-phase Lord Vaelor boss battle, Endless Mode, tight AABB collision, platform drop-through, custom 16-bit pixel-art sprite sheets, Web Audio gothic chiptune BGM/SFX, and mobile arcade touch controls.
