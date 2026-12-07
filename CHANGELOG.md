# DavBots changelog

## 2.2.0 — Paper 26.2 build 134 / Citizens

- Added class potion effects in `classes.yml` and per-bot overrides in `bots.yml`.
- Supports levels 1–100, finite durations through months, and infinite effects.
- Timers retain their deadlines across unchanged YAML reloads, despawns, and restarts.
- An explicit per-bot `off` masks the corresponding class effect.
- No default-effect changes, profile migration, or changes to the Paper 26.3 native release.


## 2.1.5

**Native build for Paper 26.3 build 261, Java 25.** Install only the matching JAR. For Paper 26.2 build 134, the prior native build remains available in [v2.1.2](https://github.com/simpolXD/DavBots/releases/tag/v2.1.2). This release is not the Citizens build used on AbyssalDominion.

- A lethal combat hit takes the bot offline and records its cause of death. A dead bot does not auto-restore on restart.
- Open **DavBots → Bot Actions → Respawn Bot** to restore the saved profile. Practice fights still stop before a lethal hit.
- Bot names no longer modify the shared scoreboard, avoiding conflicting team cleanup during removal.
- Removed the duplicate Back arrow in Bot Actions. Preserved the 26.3 LuckPerms cache path, existing bot identities, data, and commands.

Stop Paper and back up your DavBots JAR and data folder before upgrading. Use the attached SHA-256 to verify the download.


## 2.1.2

- Stop retrying unexpected simulated-player disconnects, and persist the offline state through shutdown so a failed connection cannot re-arm its restore loop.
- Existing profiles and runtime plugin ID are unchanged. Manually spawn a stopped bot once the underlying plugin conflict is addressed.
- Separate native JARs for Paper 26.2 build 134 and Paper 26.3 build 261; Java 25 is required.

- Both exact JARs passed a bounded eight-bot spawn, save, and restart persistence test. Native compatibility with connection-inspecting plugins is not guaranteed.

## 2.1.1

- Adapt native damage and knockback handling to Paper 26.2 build 134.
- Persist manual despawns when a shutdown follows immediately.
