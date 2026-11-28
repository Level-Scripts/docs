---
description: >-
  Motels and apartment buildings: rent by the hour or day, keys, storage,
  wardrobe, dirt and cleaning, player owned properties and an in-game creator.
icon: hotel
cover: ../../.gitbook/assets/cover_lvl_motel.png
coverY: 0
layout:
  width: default
  cover:
    visible: true
    size: hero
    mask: none
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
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

<table data-search="false"><thead><tr><th>Resource</th><th></th></tr></thead><tbody><tr><td><a href="/broken/pages/d4NA0CdP3xV910vBZMWD">lvl_core</a></td><td>required</td></tr><tr><td><a href="https://github.com/overextended/ox_lib/releases/latest">ox_lib</a></td><td>required</td></tr><tr><td><a href="https://github.com/overextended/oxmysql/releases/latest">oxmysql</a></td><td>required</td></tr><tr><td>ox_target or qb-target</td><td>optional, without a target the script uses text UI</td></tr><tr><td>Framework</td><td>ESX Legacy, QBCore, Qbox, ND Core, ox_core</td></tr><tr><td>Inventory</td><td>ox_inventory, qs-inventory, codem-inventory, core_inventory, tgiann-inventory, origen_inventory, qb-inventory, ps-inventory, lj-inventory or your framework's own inventory, ox_inventory recommended for the storage</td></tr><tr><td>illenium-appearance, qb-clothing or esx_skin</td><td>optional, for the wardrobe</td></tr></tbody></table>

Framework and inventory are detected automatically, you can set them in [lvl\_core configuration](/broken/pages/av8LK3P5tlh8kzXPub9z).
