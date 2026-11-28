---
cover: ../../.gitbook/assets/cover_lvl_rc.png
coverY: 0
layout:
  cover:
    visible: true
    size: full
description: >-
  RC cars and drones as inventory items: camera, damage and repair, colours, jump and boost, police drone with spotlight and identity scan, charging stations.
---

# RC Vehicles & Drones

[Buy on Tebex](https://level-scripts.tebex.io/package/rc) | [Discord](https://www.discord.gg/UKqwhpjczw)

## Features

- RC cars (RC Bandito, RC Tank) and drones, any addon model through the config
- Every RC is an item that keeps its name, parts, battery, condition and colour, so it can be traded
- Camera with normal, night vision and thermal mode and mouse wheel zoom, microphone that hears around the RC, antenna for longer range
- Damage from crashes, gunfire and water, repair with an RC Repair Kit
- Colours and liveries in the controller panel
- Jump, boost, horn and lights on RC cars
- Police drone: job lock, thermal camera, spotlight every nearby player sees, crosshair, lock on a player and identity scan up to 15 m
- Charging stations with a prop and price per 1 %: put a battery in, take it out charged or early with a refund, break-ins with a crowbar minigame
- Charging boxes players place themselves with a placement preview: slots, price per 1 %, name, map blip, earnings withdrawal and electricity with a solar panel upgrade
- Your placed RC cars and drones on the minimap
- Shop with an NPC shop keeper
- `/rcrecall` for stuck RC, no-place zones, Discord logs, exports for developers
- Target or text UI interaction, English and Czech

## Requirements

| Resource                                                           |                                                                                                                                                                                                                       |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [lvl_core](../../lvl_core/README.md)                               | required                                                                                                                                                                                                              |
| [ox_lib](https://github.com/overextended/ox_lib/releases/latest)   | required                                                                                                                                                                                                              |
| [oxmysql](https://github.com/overextended/oxmysql/releases/latest) | required                                                                                                                                                                                                              |
| Framework                                                          | ESX Legacy, QBCore, Qbox, ND Core, ox_core                                                                                                                                                                            |
| Inventory                                                          | ox_inventory, qs-inventory, codem-inventory, core_inventory, tgiann-inventory, origen_inventory, qb-inventory, ps-inventory, lj-inventory or your framework's own inventory, ox_inventory recommended (item metadata) |
| ox_target or qb-target                                             | optional, without a target the script uses text UI                                                                                                                                                                    |

Framework and inventory are detected automatically, you can set them in [lvl_core configuration](../../lvl_core/configuration.md).
