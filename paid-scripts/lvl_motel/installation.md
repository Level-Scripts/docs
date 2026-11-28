# Installation

{% hint style="info" %}
Updating from an older lvl\_motel that used the `lvl_motel_rooms` table: replace the whole folder. Rentals and access from `lvl_motel_rooms` and `lvl_motel_keys` are copied once on the first start and storage contents are kept. Motels from the old config are not read anymore, they are created from the built-in starter set.
{% endhint %}

1. Put `lvl_motel` into your resources.
2. Add it to `server.cfg` after lvl\_core:

```
ensure lvl_core
ensure lvl_motel
```

3. Add the items to your inventory:

{% tabs %}
{% tab title="ox_inventory" %}
`ox_inventory/data/items.lua` (also in `INSTALL/ox_items.txt`):

```lua
['police_ram'] = {
    label = 'Police ram',
    weight = 8000,
    stack = false,
},

['motel_key'] = {
    label = 'Room key',
    weight = 50,
    stack = false,
},
```
{% endtab %}

{% tab title="qb-inventory" %}
`qb-core/shared/items.lua`:

```lua
['police_ram'] = { name = 'police_ram', label = 'Police ram', weight = 8000, type = 'item', image = 'police_ram.png', unique = true, useable = false, shouldClose = true, description = '' },
['motel_key'] = { name = 'motel_key', label = 'Room key', weight = 50, type = 'item', image = 'motel_key.png', unique = true, useable = false, shouldClose = true, description = '' },
```
{% endtab %}

{% tab title="ps-inventory" %}
`qb-core/shared/items.lua`:

```lua
['police_ram'] = { name = 'police_ram', label = 'Police ram', weight = 8000, type = 'item', image = 'police_ram.png', unique = true, useable = false, shouldClose = true, description = '' },
['motel_key'] = { name = 'motel_key', label = 'Room key', weight = 50, type = 'item', image = 'motel_key.png', unique = true, useable = false, shouldClose = true, description = '' },
```
{% endtab %}

{% tab title="lj-inventory" %}
`qb-core/shared/items.lua`:

```lua
['police_ram'] = { name = 'police_ram', label = 'Police ram', weight = 8000, type = 'item', image = 'police_ram.png', unique = true, useable = false, shouldClose = true, description = '' },
['motel_key'] = { name = 'motel_key', label = 'Room key', weight = 50, type = 'item', image = 'motel_key.png', unique = true, useable = false, shouldClose = true, description = '' },
```
{% endtab %}

{% tab title="qs-inventory" %}
`qs-inventory/shared/items.lua`:

```lua
['police_ram'] = { name = 'police_ram', label = 'Police ram', weight = 8000, type = 'item', image = 'police_ram.png', unique = true, useable = false, shouldClose = true, description = '' },
['motel_key'] = { name = 'motel_key', label = 'Room key', weight = 50, type = 'item', image = 'motel_key.png', unique = true, useable = false, shouldClose = true, description = '' },
```
{% endtab %}

{% tab title="codem-inventory" %}
Add them to the item list of codem-inventory (see its documentation), same format as QBCore:

```lua
['police_ram'] = { name = 'police_ram', label = 'Police ram', weight = 8000, type = 'item', image = 'police_ram.png', unique = true, useable = false, shouldClose = true, description = '' },
['motel_key'] = { name = 'motel_key', label = 'Room key', weight = 50, type = 'item', image = 'motel_key.png', unique = true, useable = false, shouldClose = true, description = '' },
```
{% endtab %}

{% tab title="core_inventory" %}
core\_inventory reads items from your framework: on ESX use the SQL below, on QBCore add them to `qb-core/shared/items.lua`.

```sql
INSERT INTO `items` (`name`, `label`, `weight`) VALUES ('police_ram', 'Police ram', 8), ('motel_key', 'Room key', 1);
```
{% endtab %}

{% tab title="tgiann-inventory" %}
Add them to the item list of tgiann-inventory (see its documentation), same format as QBCore:

```lua
['police_ram'] = { name = 'police_ram', label = 'Police ram', weight = 8000, type = 'item', image = 'police_ram.png', unique = true, useable = false, shouldClose = true, description = '' },
['motel_key'] = { name = 'motel_key', label = 'Room key', weight = 50, type = 'item', image = 'motel_key.png', unique = true, useable = false, shouldClose = true, description = '' },
```
{% endtab %}

{% tab title="origen_inventory" %}
Add them to the item list of origen\_inventory (see its documentation), same format as QBCore:

```lua
['police_ram'] = { name = 'police_ram', label = 'Police ram', weight = 8000, type = 'item', image = 'police_ram.png', unique = true, useable = false, shouldClose = true, description = '' },
['motel_key'] = { name = 'motel_key', label = 'Room key', weight = 50, type = 'item', image = 'motel_key.png', unique = true, useable = false, shouldClose = true, description = '' },
```
{% endtab %}

{% tab title="framework" %}
Old ESX inventory: the SQL below. Old QBCore inventory: `qb-core/shared/items.lua` in the QBCore format.

```sql
INSERT INTO `items` (`name`, `label`, `weight`) VALUES ('police_ram', 'Police ram', 8), ('motel_key', 'Room key', 1);
```
{% endtab %}
{% endtabs %}

4. Copy `INSTALL/police_ram.png` into the image folder of your inventory (`ox_inventory/web/images`, `qb-inventory/html/images`...).
5. Give the `police_ram` to your police (armory, shop or job items). `motel_key` is only needed with `Config.KeyItem.enabled`.
6. Start the server. Tables and the starter set of 6 motels and 5 apartment buildings are created automatically.
7. Use `/moteladmin` to change, add or delete properties. Nothing about properties is in the config.

## Database

Created automatically. Import `INSTALL/lvl_motel.sql` manually only if the tables were not created.

| Table | Content |
| --- | --- |
| `lvl_motel_properties` | Motels and apartment buildings, reception, owner, balance, sale price |
| `lvl_motel_units` | Units, number, type, price, door position |
| `lvl_motel_rentals` | Rented units, tenant, paid until, lock, seal, dirt, autopay |
| `lvl_motel_access` | Players with access and their permissions |
| `lvl_motel_staff` | Staff of player owned properties |
| `lvl_motel_payments` | Rent and cleaning payments |
| `lvl_motel_interiors` | Interior points changed in the creator |
| `lvl_motel_occupants` | Players who were inside a unit when they left |
