# W4VE Companion

[![Release](https://img.shields.io/github/v/release/CodeW4VE/w4ve-companion?label=release)](https://github.com/CodeW4VE/w4ve-companion/releases)
![Minecraft](https://img.shields.io/badge/minecraft-1.21%20or%20newer-62B47A)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Slash commands for MCDReforged and [W4VE](https://github.com/CodeW4VE/w4ve) plugins. `/stats rank used water_bucket` does what typing `!!stats rank used water_bucket` in chat does, with Tab completion and without the message in chat.

![Tab completion for /stats in the chat box](docs/img/companion.jpg)

Server-side only. Players install nothing.

## Installation

Put the jar from [Releases](https://github.com/CodeW4VE/w4ve-companion/releases) in the server's `mods/`, next to [Fabric API](https://modrinth.com/mod/fabric-api). With W4VE:

```
w4ve install w4ve-companion
```

Requires Minecraft 1.21 or newer, Fabric Loader 0.16 or newer and Java 21.

## Configuration

The first start writes `config/w4ve-companion.json`. Each entry is a slash command, in lower case, and the `!!command` it stands for:

```json
{
  "commands": {
    "stats": "!!stats",
    "pb": "!!pb"
  }
}
```

Restart the server to apply changes. `/w4ve`, `/stats`, `/pb` and `/dig-all` complete their usual arguments. Any other command works without suggestions.

## How it works

MCDReforged and W4VE read chat commands from the server log, and a slash command never reaches the log as chat. The mod writes that line on behalf of the player, so plugins need no changes.

- It only writes the name of the player who typed the command. `/execute as` and command blocks are refused.
- Permissions are still decided by MCDReforged or W4VE.
- A command name that already exists in the server is left alone.

## Building

```
./gradlew build
```

The jar is written to `build/libs/`.

## License

[MIT](LICENSE)
