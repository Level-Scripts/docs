---
cover: ../../.gitbook/assets/cover_lvl_motel.png
coverY: 0
layout:
  cover:
    visible: true
    size: full
description: >-
  Motels and apartment buildings: rent by the hour or day, keys, storage, wardrobe, dirt and cleaning, player owned properties and an in-game creator.
---

# lvl\_motel

[Buy on Tebex](https://level-scripts.tebex.io/package/motel) | [Discord](https://www.discord.gg/UKqwhpjczw)

## Features

* Motels with a door per room and apartment buildings with a receptionist and a list of all units
* 6 motels and 5 apartment buildings created on the first start, everything else in the in-game creator
* Four unit types: motel room, basic, standard and luxury apartment, each with its own interior, storage size and price
* Rent by the hour or by the day, shorter rents cost more per hour, 30 second tour before renting
* Automatic renewal from the bank, also for offline players
* Shared access with permissions (storage, wardrobe, extend, share) or physical key items with lock change
* Private storage and wardrobe in every unit, every unit is its own instance
* Units get dirty over time: trash appears inside, pick it up or order a cleaner who comes and cleans
* Players can buy a property, set prices, hire staff and collect the rent, with a city tax
* Police can breach the door with a ram and seal the unit
* `/moteladmin` creator: properties, units, receptions, owners, interiors and a search over properties, owners and tenants
* Exports for other scripts, Discord logs, English and Czech

## Requirements

| Resource | |
| --- | --- |
| [lvl\_core](../../lvl_core/README.md) | required |
| [ox\_lib](https://github.com/overextended/ox_lib/releases/latest) | required |
| [oxmysql](https://github.com/overextended/oxmysql/releases/latest) | required |
| ox\_target or qb-target | optional, without a target the script uses text UI |
| Framework | ESX Legacy, QBCore, Qbox, ND Core, ox\_core |
| Inventory | ox\_inventory, qs-inventory, codem-inventory, core\_inventory, tgiann-inventory, origen\_inventory, qb-inventory, ps-inventory, lj-inventory or your framework's own inventory, ox\_inventory recommended for the storage |
| illenium-appearance, qb-clothing or esx\_skin | optional, for the wardrobe |

Framework and inventory are detected automatically, you can set them in [lvl\_core configuration](../../lvl_core/configuration.md).
