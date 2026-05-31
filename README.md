# ReaperWild

RocketMod plugin for Unturned.

## What It Does

- Adds random teleport with `/wild`.
- `/rtp` is an alias.
- Picks random X/Z coordinates inside the map boundary with configured border padding.
- Uses the map ground height and adds a configured ground offset.
- Avoids water when `AvoidWater` is enabled.
- Cooldowns are stored only in memory.

## Commands

- `/wild`
- `/rtp`

## Permission

- `reaperwild.wild`

## Install

Drag the included `Plugins` folder into the server's `Rocket` folder.

```text
Rocket/
  Plugins/
    ReaperWild.dll
    ReaperWild/
      ReaperWild.configuration.xml
      ReaperWild.en.translation.xml
```

No extra `Libraries` DLLs are required beyond normal Rocket/Unturned server libraries.

## Current Server Config

- Cooldown: 300 seconds
- Max attempts: 40
- Border padding: 80
- Ground offset: 3
- Avoid water: true
