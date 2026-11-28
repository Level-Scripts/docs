# Configuration

`config/config.lua`. Language, currency, framework, inventory, notify and target come from lvl\_core. Properties and units are not in the config, they are managed in game with `/moteladmin`.

## General

```lua
Config.AdminCommand = 'moteladmin' -- opens the admin menu (lvl_core admin groups or ACE lvl.admin)
Config.Webhook = 'motel'           -- webhook key in lvl_core/server/config.lua or a full URL

-- Police: can seal units, open the storage and breach the door with the item below
Config.PoliceItem = 'police_ram'
Config.RaidTime = 5000 -- ms

Config.Interact = 'textui'  -- 'textui' (key at the door) or 'target'
Config.PressKey = 38        -- textui key (38 = E)
Config.DoorDistance = 6.0   -- max distance from the door or reception for any action (checked by the server)
Config.TimeForPreview = 30  -- tour length in seconds

-- routing buckets: unit = room + unit id, tour and admin visit = preview + player id
Config.Buckets = { room = 50000, preview = 60000 }
```

## Reception and blips

```lua
Config.Reception = {
    model = 'a_f_y_business_02', -- receptionist ped for properties that have a reception point
    scenario = 'WORLD_HUMAN_CLIPBOARD',
}

-- Map blips, can be turned off per property in the admin menu
Config.Blips = {
    enabled = true,
    motel = { sprite = 475, color = 3, scale = 0.7 },
    apartment = { sprite = 476, color = 3, scale = 0.7 },
}
```

## Rent

```lua
Config.RentOptions = { 1, 6, 24, 72, 168, 336 } -- offered rent lengths in hours
Config.HourMarkup = 1.5   -- rents shorter than 24 hours cost this many times more per hour than the daily price
Config.MaxDays = 60       -- max time paid in advance
Config.Limit = 2          -- units one player can rent in one property
Config.RentExpires = true        -- unit is released when the rent runs out
Config.ClearStashOnExpiry = true -- empty the storage so the next tenant does not get it
Config.WarnHours = 24            -- warn on join when this many hours are left
Config.ExpiryCheckMinutes = 5

Config.AutoPay = {
    enabled = true,
    hours = 24,
    offline = true, -- also charge players who are offline (ESX, QBCore and Qbox)
}
```

## Owners and society

```lua
Config.Society = { enabled = false, job = 'police', percent = 50 }

-- Players can buy a property (sale price is set in the admin menu, 0 = not for sale)
Config.Ownership = {
    enabled = true,
    tax = 10,      -- % of every rent payment that the owner does not get
    sellBack = 70, -- % of the sale price the owner gets back when selling the property to the city
    maxStaff = 5,
}
```

## Dirt and cleaning

```lua
Config.Dirt = {
    enabled = true,
    perHour = 1.0,        -- dirt added per hour of rent (100 = fully dirty)
    pickTime = 2500,      -- ms to pick up one piece of trash
    feeFrom = 75,         -- from this dirt level an extension costs an extra cleaning fee
    fee = 250,
    cleaner = { price = 300, minutes = 10, model = 's_f_m_maid_01' }, -- cleaner price, how long the cleaning takes and the maid ped that comes to clean
    props = {
        'prop_cs_box_clothes', 'prop_ld_flow_bottle', 'prop_food_bs_bag_01', 'prop_rub_binbag_01',
        'prop_pizza_box_01', 'prop_cs_beer_bot_01', 'prop_rub_litter_03', 'prop_food_cb_bag_01',
    },
}
```

## Key items

```lua
Config.KeyItem = {
    enabled = false,
    item = 'motel_key',
    price = 50,
}
```

## Unit types

```lua
Config.Tiers = {
    motel    = { label = 'Motel room',         interior = 'motel_small',      price = 500,  slots = 50,  weight = 100000 },
    cheap    = { label = 'Basic apartment',    interior = 'apartment_low',    price = 700,  slots = 60,  weight = 150000 },
    standard = { label = 'Standard apartment', interior = 'apartment_medium', price = 1200, slots = 80,  weight = 250000 },
    luxury   = { label = 'Luxury apartment',   interior = 'apartment_high',   price = 2500, slots = 120, weight = 400000 },
}
```

`interior` is a name from `config/interiors.lua`. Its entrance, storage, wardrobe and trash spots can be changed in game in `/moteladmin`, Interiors.

## Wardrobe

`Config.OutfitMenu` opens illenium-appearance, qb-clothing or esx\_skin, whichever is started. Replace the function to use another clothing script.

## Exports

All exports are server side unless marked as client. `player` is a server id or an identifier, so offline players work too.

| Export | |
| --- | --- |
| `exports.lvl_motel:getRentals(player)` | Units the player rents: `id`, `property`, `propertyLabel`, `propertyType`, `number`, `label`, `tier`, `price`, `tenant`, `tenantName`, `paidUntil`, `left` (seconds), `locked`, `sealed`, `autopay`, `dirt` |
| `exports.lvl_motel:hasRental(player)` | `true` when the player rents at least one unit |
| `exports.lvl_motel:getAccess(player)` | Units the player rents or has access to, same fields plus `isTenant` and `perms` (`storage`, `cloakroom`, `add_days`, `add_player`) |
| `exports.lvl_motel:hasAccess(player, unitId, perm)` | `true` for the tenant or a player with access. With `perm` the access must include that permission |
| `exports.lvl_motel:getUnit(unitId)` | One unit with the fields above and `vacant`, or `nil` |
| `exports.lvl_motel:getInside(source)` | Unit id the player is in and `true` when it is a tour, or `nil` |
| `exports.lvl_motel:getProperties()` | All properties: `id`, `label`, `type`, `total`, `occupied`, `owner`, `ownerName`, `salePrice` |
| `exports.lvl_motel:getOwnedProperties(player)` | Properties the player owns: `id`, `label`, `type`, `total`, `balance` |
| `exports.lvl_motel:addRentTime(unitId, hours)` | Adds (or with a negative value removes) rent time, returns `true` on success |
| `exports.lvl_motel:setLocked(unitId, locked)` | Locks or unlocks a rented unit |
| `exports.lvl_motel:setSealed(unitId, sealed)` | Seals or unseals a rented unit |
| `exports.lvl_motel:evict(unitId)` | Ends the rent, players inside are moved out |
| `exports.lvl_motel:isInside()` | Client. `true` while the player is inside a unit (not on a tour) |
| `exports.lvl_motel:getCurrentUnit()` | Client. The unit the player is in: `id`, `property`, `propertyLabel`, `propertyType`, `number`, `tier`, `preview`, or `nil` |
| `exports.lvl_motel:leaveUnit()` | Client. Moves the player out of the unit, for example before a jail teleport |

```lua
local rentals = exports.lvl_motel:getRentals(source)
for _, unit in ipairs(rentals) do
    print(unit.label, math.floor(unit.left / 3600) .. ' h left')
end

if exports.lvl_motel:hasAccess(source, unitId, 'storage') then
    -- the player may use the storage of this unit
end
```
