# CyMod

Optional Discord member screening and moderation for Cynthia.

## Getting started

Use Python 3.11 and compatible Cynthia 2.x. Merge into `plugins.toml` and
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

**What can moderators use?** `/insight`, `/greet`, and `/test_join`, subject to
Cynthia command access and Discord moderation permissions.

**Is this the LLM safety filter?** No; CyLLM owns that separately.

[Moderation guide](https://serenegrace.io/docs/cynthia/plugins/cymod/).
Licensed under GPL-3.0-or-later.
