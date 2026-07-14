---
description: 'Configuration file: config.yml'
icon: gear
---

# Configuration

This module modifies the style of chat messages for all users.

## General

```yml
modules:
  # Global format module (The group format will continue working even if you disable this module)
  #
  # The formatting module applies to all users, if used in conjunction with the groups module,
  # it will only apply if the user's group does not have formatting enabled
  #
  # Format module loaded from config.yml (do not delete this if you disable the formatting module)
  format: true
```

* modules.format: Enable/disable the full module.

***

## Module

```yml
chat:
  # Global chat format (modules.format)
  # You can use placeholders from the PlaceholderAPI
  # Preferably use MiniMessage colors, although legacy colors (&) will also work
  format: "%luckperms_prefix%&a%player_name% &e>> &7<message>"
```

* chat.format: The global format (supports PlaceholerAPI, MiniMessage and legacy colors).\
  \- Use `<message>` to replace it with the player's message.\
  \- You can use MiniMessage to add Tooltip and hover actions.
