# DavBots

<img src="assets/dav-davbots-icon.webp" width="96" height="96" alt="DavBots icon">

Create and manage simulated players on Minecraft Paper. Normal, Neutral and Hostile bots have different behavior; you can configure movement, combat, equipment and restoration from an in-game menu or console.

## Pick the exact build

DavBots uses Paper's server internals. Install one matching artifact only; matching the Minecraft version without the matching Paper build is not enough.

| DavBots | Paper | Java | Backend |
| --- | --- | --- | --- |
| [2.2.0](https://github.com/simpolXD/DavBots/releases/tag/v2.2.0) | **26.2 build 134** | **25** | Citizens on plugin-heavy servers (tested) |
| [2.1.5](https://github.com/simpolXD/DavBots/releases/tag/v2.1.5) | **26.3 build 261** | **25** | Native |
| [2.1.2](https://github.com/simpolXD/DavBots/releases/tag/v2.1.2) | **26.2 build 134** | **25** | Native |

Find the matching artifact in [Releases](https://github.com/simpolXD/DavBots/releases). Check the supplied SHA-256 for the file you download. Native bots use synthetic connections; compatibility with connection-inspecting plugins is not guaranteed. The 2.2.0 release is for the Paper 26.2 build 134 Citizens deployment. Do not replace the 26.3 native JAR with it.

## Install

1. Stop Paper. For the 2.2.0 Citizens build, install compatible Citizens and set `backend: citizens` in `plugins/DavBots/config.yml` before starting. If upgrading, back up the entire `plugins/DavBots/` directory and current JAR.
2. Install the matching JAR in `plugins/`, leaving just one DavBots JAR there. Start Paper and confirm DavBots reports **Ready** without warnings or errors.
3. As an operator, stand on a clear, loaded location and use `/davbots spawn PracticeBot normal`. From console, also specify the world and safe coordinates: `davbots spawn PracticeBot normal world X Y Z`.
4. Open `/davbots` to change behavior, equipment or game mode. In 2.1.5, a dead bot stays offline until you choose **Bot Actions → Respawn Bot**; its cause of death is shown in the menu. In the equipment menu, put an item in the slot above its matching marker. To end a session and switch off its automatic restoration, run `/davbots stop PracticeBot`.

| Command | What it does |
| --- | --- |
| `/davbots list` or `/davbots info PracticeBot` | Inspect the profile and live status. |
| `/davbots brain PracticeBot off` | Turn off roaming/hunting. Retaliation is controlled separately. |
| `/davbots inventory PracticeBot` | Edit equipment for the online bot. |
| `/davbots save PracticeBot` | Save the current location and inventory. |
| `/davbots perf` | Inspect bot counts, tick timings, queue and chunk-ticket use. |
| `/davbots reload` | Validate and apply supported configuration changes. |

Operators have the default administration permissions. For delegated access, use `davbots.admin` plus the action node (such as `davbots.spawn`); Hostile spawning also requires `davbots.spawn.hostile`. The separate `davbots.owner` tier is scoped to bot profiles assigned to the player UUID.

To configure timed or permanent potion effects, see [Potion effects setup](EFFECTS.md).

Edit `config.yml`, `classes.yml`, `dialogue.yml` and `bots.yml` under `plugins/DavBots/` for server defaults, class profiles, dialogue and per-bot overrides. Back up the data directory before configuration or build changes. To roll back, stop Paper, restore the old matching JAR and backed-up data, then restart and verify your profiles.

The repository publishes release binaries and instructions; it does not ship private server data.
