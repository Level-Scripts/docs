# FAQ

<details>

<summary>No such export RegisterShop in resource ox_inventory (ox_inventory only)</summary>

ox\_inventory had an error on start, so its shop export was never created. Fix the first ox\_inventory error in the console. lvl\_rc retries for 30 seconds and registers the shop again when ox\_inventory restarts.

</details>

<details>

<summary>Using the item does nothing</summary>

On ox\_inventory the item needs its client export in `items.lua`: `lvl_rc.placeRCcar` (RC cars and drones), `lvl_rc.useController` (controller) or `lvl_rc.placeChargeBox` (charging box). On other inventories the items are registered as usable automatically, check that the item names match `Config.Cars`, `Config.Items` and `Config.Chargers.box.item`.

</details>

<details>

<summary>I cannot target the RC, the shop or the charging station</summary>

Without ox\_target or qb-target set `Config.Interact = 'textui'`. It is also used automatically when lvl\_core runs without a target.

</details>

<details>

<summary>My RC is stuck or lost</summary>

Use `/rcrecall`. An RC that disappears from the world is returned to the inventory automatically after 15 seconds.

</details>

