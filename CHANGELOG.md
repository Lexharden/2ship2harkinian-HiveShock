# Changelog

All notable changes to 2Ship-HiveShock. Format based on [Keep a Changelog](https://keepachangelog.com/).
Each `## [vX.Y.Z]` section is published as the release notes of that tag.

## [v1.2.0] - 2026-12-16

### Added
- `Use Enemy Limits` option (`gRemote.HiveShock.UseLimits`, on by default). Turn it off to ignore the enemy limits: every
  enemy enters right away, up to a safety cap of 100 alive and one boss at a time.
- The log says why the spawn queue or a command is waiting (one line per cause every 5 s).

### Changed
- Swimming no longer blocks spawns and dangerous effects.

### Fixed
- Land enemies no longer appear on a lake bed: they wait for dry ground near Link, and flyers appear over the surface.

## [v1.1.0] - 2026-11-05

### Added
- New spawns: `nejiron`, `dodongo`, `takkuri`, `death_armos`, `gerudo_pirate` (`kaizoku`), `gomess` and the boss
  `odolwa` and `majora` (only Majora's Wrath, the final phase; one boss at a time). They fight without intro cutscenes,
  rewards or save changes. Majora's Wrath treats its spawn point as the arena centre and defeating it does not start
  the credits.
- `spawn_unavailable` event when a spawn cannot be placed repeatedly; retries now slow down instead of every second.
- `HiveShock_IsSpawningActor()` so actors can tell they were created by HiveShock without extra bits in `params`.

### Changed
- `time_skip` on the final day no longer stops at ~00:09:00: crossing the dawn brings the moon down.
- The `0x4000` aggro bit is only added to the actors that read it; the new spawns keep their `params` untouched.

### Fixed
- Going to the title screen no longer sends a `spawn_queue` event and a capacity snapshot on every frame.

## [v1.0.1] - 2026-10-26

### Fixed
- Enemies could not be spawned in Termina Field: the map's own enemies filled the `MaxSceneEnemies` cap and blocked the
  whole queue. Native enemies now count only up to a quarter of the cap; elsewhere the count is unchanged.
- `fairy` and `bombchu` no longer wait behind an enemy that has no room, since they use no budget.
- Transient objects are no longer loaded past the end of the scene object space.

### Changed
- One more transient object slot is available in large scenes (minimum free slots 3 -> 2).
- Log lines for waiting spawns now include alive, scene, native, actor and free object slot counts.

## [v1.0.0] - 2026-10-14

First release of 2Ship-HiveShock, based on 2 Ship 2 Harkinian `develop` (`f1dda4c28`).

### Added
- **HiveShock server**: built-in TCP server (default port `43000`, optional access token) so an external companion
  app can control the live game. Windows, Linux and macOS.
- **Enemy spawns** with a persistent queue (survives scene changes, death and the title screen) and an admission
  system: enemy load limit, elite head start, elite priority and hard caps.
- **Player effects**: impulse, knockback, freeze, shock, fire, heal, damage, instant kill, rupees, magic, bombs,
  blast, keg, rupee rain, hearts, invert, jinx and rescue.
- **Buffs**: speed, slow, invincibility, infinite magic, damage up and haste, with tint feedback.
- **Time and world**: freeze/resume time, time skip, moon crash, owl statue warps, delete save.
- **Events to the companion** (port `43002`): deaths, capacity, freed slots, spawn queue and rejected spawns.
- **Menu** `Network > HiveShock` (port, token, limits, on-screen enemy counter) and `PlayerRescue` cheat.
- Documentation: `docs/HIVESHOCK.md` (protocol, commands, CVars).
- Release workflow publishing Windows (`.zip`), macOS (`.dmg`) and Linux (`.appimage`) builds, and a no-tabs CI check.
- Fork credit on the title screen.

### Changed
- Engine hooks for buff tint, invincibility and the damage multiplier target (`z_actor.c`, `z_parameter.c`,
  `z_collision_check.c`).
- Spawned enemies (Dinofos, Egol, Firefly, Floormaster, Iron Knuckle, Jso, Redead, Wallmaster, Attack Niw) can fight
  without their usual parent, path or cutscene.

### Fixed
- `En_Attack_Niw` no longer dereferences a missing parent when spawned directly.
- `scripts/check-no-tabs.sh` is now executable so the no-tabs workflow can run it.
