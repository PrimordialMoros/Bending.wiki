## General information

The bending plugin currently supplies 3 base commands:

| Base Command | Aliases                               | Description         |
|--------------|---------------------------------------|---------------------|
| `bending`    | `bending, bend, b, avatar, atla, tla` | [[Getting Started]] |
| `preset`     | `presets, preset, pr, p`              | [[Presets]]         |
| `modify`     | `bmodify, bmod, bm, modify, mod`      | [[Modifiers]]       |

Command argument syntax: `<required argument> [optional argument]`

## Player commands

| Command                          | Permission                 | Description                                                           |
|----------------------------------|----------------------------|-----------------------------------------------------------------------|
| `/bending help`                  | `bending.command.help`     | View list of Bending commands                                         |
| `/bending version`               | `bending.command.version`  | Show plugin version and author                                        |
| `/bending display <element>`     | `bending.command.display`  | List all available abilities for that element                         |
| `/bending choose <element>`      | `bending.command.choose`   | Choose the specified element                                          |
| `/bending binds`                 | `bending.command.help`     | View a list of binds for the specified player (defaults to self)      |
| `/bending info <ability>`        | `bending.command.info`     | View info (description and instructions) for the specified ability    |
| `/bending bind <ability> [slot]` | `bending.command.bind`     | Bind the specified ability to a slot (defaults to currently selected) |
| `/bending clear [slot]`          | `bending.command.bind`     | Clear the specified slot (or all slots if no argument is specified)   |
| `/bending toggle`                | `bending.command.toggle`   | Toggles your bending on/off                                           |
| `/preset list`                   | `bending.command.preset`   | List all available presets                                            |
| `/preset create <name>`          | `bending.command.preset`   | Create a preset with the given name                                   |
| `/preset remove <name>`          | `bending.command.preset`   | Delete the preset with the given name                                 |
| `/preset bind <name>`            | `bending.command.preset`   | Bind the preset with the given name                                   |

## Admin commands

| Command                              | Permission                 | Description                                |
|--------------------------------------|----------------------------|--------------------------------------------|
| `/bending reload`                    | `bending.command.help`     | Reload the plugin config, translations etc |
| `/bending add <element> [player]`    | `bending.command.add`      | Add the specified element                  |
| `/bending remove <element> [player]` | `bending.command.remove`   | Remove the specified element               |
| `/modify <arguments>`                | `bending.command.modify`   | Modify an ability or element attribute     |

As an administrator you can supply some commands with an optional [player] argument at the end to perform the command for the specified player instead.

| Command                              | Permission                     |
|--------------------------------------|--------------------------------|
| `/bending choose <element> [player]` | `bending.command.choose.other` |
| `/bending add <element> [player]`    | `bending.command.add.other`    |
| `/bending remove <element> [player]` | `bending.command.remove.other` |
| `/modify <arguments> [player]`       | `bending.command.modify.other` |