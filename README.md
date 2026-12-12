# W4VE Companion

Slash commands for chat commands. `/stats rank used water_bucket` does exactly what typing
`!!stats rank used water_bucket` in chat does, without the chat. Works with **MCDR** and with the
**W4VE** guardian. Server-side only: players install nothing.

## Why

MCDR and W4VE read chat commands from the server log. A slash command never reaches the log as
chat, so this mod writes that line for the player. For the plugins nothing changes, and players
get Tab completion and no `!!` spam in chat.

## Safe by design

- It only ever writes the name of the player who typed the command.
- `/execute as <someone> run stats` and command blocks are refused, so nobody can speak in someone
  else's name to a plugin that checks permissions by name.
- Who may do what stays with MCDR or W4VE. A command name that already exists (vanilla or another
  mod) is left alone.

## Configure

`config/w4ve-companion.json`, written on first start:

```json
{
  "commands": {
    "w4ve": "!!w4ve",
    "stats": "!!stats"
  }
}
```

Each entry is a lower case slash command and the `!!command` it stands for. Restart the server to
apply. `/w4ve`, `/stats`, `/pb` (PrimeBackup) and `/dig-all` come with Tab completion for their usual
arguments. Any other `!!command` works too, just without suggestions.

## Install

Drop the jar in `mods/` next to Fabric API, or let W4VE do it:

```
w4ve install w4ve-companion
```

Minecraft 1.21 or newer, Fabric Loader 0.16+, Java 21.

## Build

```
./gradlew build      # build/libs/w4ve-companion-<version>+<minecraft>.jar
```

MIT licensed. Part of [CodeW4VE](https://github.com/CodeW4VE).
