# CyMod

Optional Discord member screening and moderation for Cynthia.

## Getting started

Use Cynthia 2.3+ and Python 3.11. Merge into `plugins.toml` and
restart through Cynthia's non-root environment:

```toml
plugins = ["serenagrace/cymod"]
```

Review the screening rules and Discord permissions before assigning the bot
a `Bouncer` role. Screening can automatically kick or ban members.
It uses `general-chat` for greetings and `user-insights` for review.

## FAQ

**How do I disable automatic screening?** Remove `Bouncer`. Removing the plugin
entry disables its commands and cog after restart.

**What can moderators use?** `/cymod insight`, `/cymod greet`, and
`/cymod testjoin`, subject to Cynthia command access and Discord permissions.

**Is this the LLM safety filter?** No; CyLLM owns that separately.

[Moderation guide](https://serenegrace.io/docs/cynthia/plugins/cymod/).
Licensed under GPL-3.0-or-later.
