# DavBots 2.2.0: configured potion effects

**Target:** Paper 26.2 build 134, Java 25. Use the Citizens backend with matching Citizens 2.0.44 (build 4263) on plugin-heavy servers. This JAR does not run on Paper 26.3; the Paper 26.3 build 261 release remains 2.1.5.

## One bot: `plugins/DavBots/bots.yml`

Merge this entry into your existing `bots:` mapping. Use the saved bot name; this does not create a bot.

```yaml
schema-version: 1
bots:
  PracticeBot:
    effects:
      strength: {level: 2, duration: 15m}
      speed: {level: 1, duration: infinite}
      haste: {level: 4, duration: '2 hours'}
      regeneration: "off"
```

## A whole class: `plugins/DavBots/classes.yml`

Add this beneath the existing `normal:`, `neutral:`, or `hostile:` entry. Keep all its other keys.

```yaml
  effects:
    regeneration: {level: 1, duration: 7d}
    speed: {level: 2, duration: 1mo}
```

Use a timed vanilla potion ID, optionally with `minecraft:`. Levels are integers from 1 to 100, matching player-facing effect levels. Finite durations support seconds, minutes, hours, days, weeks or 30-day months (up to 36 months); use `infinite` for no deadline. Instant effects are not persistent modifiers and are rejected. Each file supports up to 32 effects per configured bot or class. A per-bot entry takes precedence for the matching effect; `"off"` masks an inherited effect for that bot.

Run `/davbots reload` as an administrator after editing. A finite effect starts when its configuration first applies to a spawned bot, and the timer continues while it is offline. An unchanged reload, respawn, or cold restart does not refresh the duration. Change its level or duration to start a new timer. DavBots saves its deadlines separately in `effect-timers.dat`; do not edit that file with the server running. Keep it with the rest of `plugins/DavBots/` in backups. Existing profiles and SQLite schema are unchanged. A third-party effect already active on the same type is not overwritten.

Minecraft applies the effects and attributes; Haste does not teach bots to mine blocks. Test extreme levels on a staging server before enabling them where players fight bots. The release does not change any bot’s default effects until an admin configures them.
