---
description: >-
  Car, boat and air dealerships with test drives, financing, a used car lot,
  player run companies and stock delivery trucks. Everything is managed in game
  with /dealeradmin.
icon: car
cover: ../../.gitbook/assets/cover_lvl_dealership.png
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

# lvl\_dealership

[Buy on Tebex](https://level-scripts.tebex.io/package/dealership) | [Discord](https://www.discord.gg/UKqwhpjczw)

## Features

* Self-service shops, player owned companies and a used car lot
* Catalog tablet with search, specs, compare and up to 10 photos per car
* Showroom cars placed in game
* Test drives in a private world
* Colours: RGB, own palette or GTA paints
* Custom plates with a blocked word list
* Financing with interest, payoff and repossession
* Discount codes and voucher items
* Reservations of cars that are out of stock, watchlist with price and stock alerts
* Vehicle history report for used cars
* Return window and sell back
* Boss tablet: staff, company money, statistics, own categories (toggle in `/dealeradmin`)
* Stock orders delivered by NPC trucks
* Company vehicles and custom currency
* Admin panel `/dealeradmin` for everything
* Discord logs per dealership and event
* Exports and an event for developers, see [Exports](exports.md)

## Requirements

| Resource                                                           |                                                                                                                                                                                |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [lvl\_core](/broken/pages/d4NA0CdP3xV910vBZMWD)                    | required                                                                                                                                                                       |
| [ox\_lib](https://github.com/overextended/ox_lib/releases/latest)  | required                                                                                                                                                                       |
| [oxmysql](https://github.com/overextended/oxmysql/releases/latest) | required                                                                                                                                                                       |
| Framework                                                          | ESX Legacy, QBCore, Qbox, ND Core, ox\_core                                                                                                                                    |
| Inventory                                                          | ox\_inventory, qs-inventory, codem-inventory, core\_inventory, tgiann-inventory, origen\_inventory, qb-inventory, ps-inventory, lj-inventory or your framework's own inventory |
| ox\_target or qb-target                                            | optional, text UI prompts without it                                                                                                                                           |

Framework and inventory are detected automatically, you can set them in [lvl\_core configuration](/broken/pages/av8LK3P5tlh8kzXPub9z).
