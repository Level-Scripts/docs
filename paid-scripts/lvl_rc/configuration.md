# Configuration

Everything is in `config.lua`, the Discord webhook in `server/config.lua`.

```lua
Config = {}

-- 'target' = target eye on RC, shop and chargers, 'textui' = walk up and press E
-- textui is also used automatically when lvl_core runs without a target resource
Config.Interact = 'target'

-- Item names
Config.Items = {
    controller = 'controller',     -- opens the list of your placed RC cars and drones
    camera     = 'rc_camera',
    microphone = 'rc_microphone',
    antenna    = 'rc_antenna',
    battery    = 'rc_battery',
    repairkit  = 'rc_repairkit',   -- repairs a damaged or destroyed RC in the controller panel
}

-- signal range in metres, the antenna adds the bonus
Config.Range = 100.0
Config.AntennaBonus = 50.0

-- metres a full battery lasts for cars, seconds of flight a full battery lasts for drones
Config.BatteryDistance = 1000.0
Config.DroneBatteryTime = 300

-- how many RC cars and drones one player can have placed at the same time
Config.MaxPlaced = 2

-- name of a new RC, %d = its number
Config.DefaultName = 'RC #%d'

-- damage: RC cars and drones have a condition 0-100 that is saved on the item
Config.Damage = {
    enabled = true,
    water = true,            -- an RC that ends up in water is destroyed
    droneHit = 34,           -- condition a drone loses per bullet hit
    droneCrash = 15,         -- condition a drone loses when it hits something fast
    repairTime = 5000,       -- ms of the repair progress bar
}

-- keys while driving (GTA control ids, https://docs.fivem.net/docs/game-references/controls/)
-- label = text shown in the driving HUD
Config.Keys = {
    disconnect = { control = 38,  label = 'E' },
    camera     = { control = 47,  label = 'G' },
    cameraMode = { control = 74,  label = 'H' },
    jump       = { control = 22,  label = 'Space' },
    boost      = { control = 21,  label = 'Shift' },
    horn       = { control = 44,  label = 'Q' },
    lights     = { control = 182, label = 'L' },
    lock       = { control = 25,  label = 'RMB' },   -- police drone: lock the camera on the player in the crosshair
}

-- placing a charging box: aim with the mouse, rotate with the wheel or the arrows (GTA control ids)
Config.PlaceKeys = { confirm = 38, cancel = 177, left = 174, right = 175 }

-- camera zoom with the mouse wheel, field of view in degrees
Config.Zoom = { min = 15.0, max = 80.0, step = 5.0 }

-- abilities of RC cars (each car can turn them off in Config.Cars)
Config.Abilities = {
    jumpForce = 6.0,
    jumpCooldown = 1500,     -- ms
    boostSpeed = 8.0,        -- m/s added
    boostCooldown = 4000,    -- ms
    boostBattery = 1.0,      -- % of battery one boost costs
}

-- colours in the controller panel: GTA colour index + hex for the swatch
Config.Colors = {
    { index = 111, hex = '#F0F0F0' },
    { index = 0,   hex = '#0D1116' },
    { index = 4,   hex = '#99A0A5' },
    { index = 27,  hex = '#C00E1A' },
    { index = 38,  hex = '#F78616' },
    { index = 89,  hex = '#F8B658' },
    { index = 92,  hex = '#98D223' },
    { index = 53,  hex = '#155C2D' },
    { index = 70,  hex = '#0B9CF1' },
    { index = 64,  hex = '#47578F' },
    { index = 145, hex = '#621276' },
    { index = 137, hex = '#DF5891' },
}

-- key = item name of the RC
-- type    'car' or 'drone'
-- model   vehicle model for cars, prop model for drones (addon models work, stream them in your own resource)
-- job     nil = everyone, 'police' or { 'police', 'sheriff' }
-- camera  builtin = drone camera without the camera part, modes the player can switch between
Config.Cars = {
    rcbandito = {
        type = 'car',
        label = 'RC Bandito',
        model = 'rcbandito',
        job = nil,
        abilities = { jump = true, boost = true, horn = true, lights = true },
        appearance = true,
        camera = { enabled = true, normal = true, nightVision = true, thermal = true },
    },
    rcminitank = {
        type = 'car',
        label = 'RC Tank',
        model = 'minitank',
        job = nil,
        abilities = { jump = false, boost = false, horn = true, lights = true },
        appearance = true,
        camera = { enabled = true, normal = true, nightVision = true, thermal = true },
    },
    rc_drone = {
        type = 'drone',
        label = 'Drone',
        model = 'reh_prop_reh_drone_02a',
        tint = nil,            -- texture variation of the prop (0, 1, 2...), nil = default
        job = nil,
        speed = 10.0,          -- m/s
        spotlight = false,
        camera = { enabled = true, builtin = true, normal = true, nightVision = false, thermal = false },
    },
    rc_policedrone = {
        type = 'drone',
        label = 'Police Drone',
        model = 'ch_prop_casino_drone_02a',   -- drone with police markings
        tint = nil,
        job = { 'police', 'sheriff' },
        speed = 15.0,
        spotlight = true,      -- L toggles a spotlight every nearby player sees
        scan = true,           -- aim the camera at a player to scan their identity (Config.Scan)
        camera = { enabled = true, builtin = true, normal = true, nightVision = true, thermal = true },
    },
}

-- identity scan of drones with scan = true: hold the camera on a player to read their ID
Config.Scan = {
    time = 2000,             -- ms the crosshair must stay on the player
    range = 15.0,            -- metres from the drone, players further away are not scanned and the scan card is hidden
    resultTime = 10,         -- seconds the result stays in the HUD
    show = { name = true, dob = true, gender = true },
}

-- RC cannot be placed in these zones
Config.NoPlaceZones = {
    { coords = vec3(441.0, -982.0, 30.7), radius = 60.0 },    -- Mission Row PD
    { coords = vec3(307.0, -595.0, 43.3), radius = 60.0 },    -- Pillbox Hill Medical
}

-- /rcrecall puts all your placed RC back into your inventory (stuck or lost RC)
-- admins can use /rcrecall [server id] for another player
Config.Recall = {
    command = 'rcrecall',
    cooldown = 60,           -- seconds
}

-- charging stations: put a battery in, it charges over time, take it out later
Config.Chargers = {
    enabled = true,
    fullChargeMinutes = 10,  -- minutes from 0 % to 100 %
    slots = 6,               -- slots in one public station, shared by all players
    perPlayer = 2,           -- batteries one player can charge in one station at the same time
    price = 2,               -- price per 1 % of charge, paid up front, the part not charged is refunded when taken out early, 0 = free
    account = 'money',       -- 'money' or 'bank', customers pay from it
    model = 'xm_base_cia_serversml_01',  -- prop spawned at every station, a list = the first model that exists is used, false = no prop
    locations = {            -- vec4: x, y, z, heading of the prop
        vec4(-1512.8602, -412.8600, 34.5919, 45.2275),
    },
    blip = false,            -- { sprite = 354, colour = 3, scale = 0.6 } or false
    robbery = {
        enabled = true,              -- players can break a station open and steal the batteries inside
        item = 'WEAPON_CROWBAR',     -- item needed to break it open, nil = no item
        police = 0,                  -- police officers on duty needed
        cooldown = 30,               -- minutes before the same station can be robbed again
        stages = 3,                  -- successful pries needed in the crowbar minigame
        steal = 2,                   -- max batteries stolen, batteries other players charge there go first
        stock = { min = 1, max = 2, charge = { 10, 60 } },   -- batteries found when nobody charges there, false = nothing
        alert = true,                -- police dispatch alert when the robbery starts
        zone = 20,                   -- width of the green zone in % of the bar, smaller = harder
        speed = 1.0,                 -- speed of the crowbar bar, higher = harder
        misses = 3,                  -- slips allowed before the robbery fails
        box = {                      -- player charging boxes, anything left out here is taken from the station values above
            enabled = true,
            stages = 6,
            zone = 10,
            speed = 1.6,
            misses = 2,
            cooldown = 60,
            steal = 3,
        },
    },
    box = {
        enabled = true,              -- players place their own charging box from an item, other players pay the owner to charge there
        item = 'rc_chargebox',
        model = 'xm_base_cia_serversml_01',
        max = 1,                     -- boxes one player can place
        slots = 6,                   -- slots in one box, shared by all players
        perPlayer = 2,               -- batteries one player can charge in one box at the same time
        price = 5,                   -- starting price per 1 % of charge, the owner changes it in Manage charger
        maxPrice = 50,               -- highest price per 1 % the owner can set
        secondsPerPercent = 5,       -- charging time per 1 % in a box
        account = 'money',           -- 'money' or 'bank', customers pay from it, the owner withdraws to it and buys the solar panel from it
        electricity = {
            city = 2,                -- $ per 1 % the owner pays for city power, taken from the box earnings
            solar = 100000,          -- price of the solar panel, with it the owner pays nothing for electricity, false = cannot be bought
        },
        blip = { sprite = 354, colour = 5, scale = 0.6 },   -- blip of boxes whose owner turns the blip on
    },
}

-- blip of your placed RC cars and drones on the minimap, false = no blips
Config.Blip = {
    car = { sprite = 646, colour = 3, scale = 0.6 },
    drone = { sprite = 43, colour = 3, scale = 0.6 },
}

-- Shop (ox_inventory uses its own shop, other inventories get a simple buy menu). Set Config.Shop = false to sell the items somewhere else
Config.Shop = {
    name = 'RC Shop',
    inventory = {
        { name = 'rcbandito', price = 2000 },
        { name = 'rcminitank', price = 3500 },
        { name = 'rc_drone', price = 4000 },
        { name = 'controller', price = 500 },
        { name = 'rc_camera', price = 1000 },
        { name = 'rc_microphone', price = 700 },
        { name = 'rc_antenna', price = 600 },
        { name = 'rc_battery', price = 300 },
        { name = 'rc_repairkit', price = 250 },
        { name = 'rc_chargebox', price = 5000 },
    },
    locations = {            -- vec4: x, y, z, heading of the shop keeper
        vec4(-1523.6921, -408.8671, 34.5919, 228.8558),
    },
    ped = { model = 'a_m_y_hipster_01', scenario = 'WORLD_HUMAN_STAND_IMPATIENT' },   -- shop keeper NPC, false = no NPC
    blip = { sprite = 646, colour = 3, scale = 0.7 },   -- false = no blip
}
```

## Adding an RC

Add an entry to `Config.Cars`, the key is the item name. Add the item to your inventory with `client = { export = 'lvl_rc.placeRCcar' }` on ox\_inventory. Addon models must be streamed by your own resource.

## Exports

| Export | |
| --- | --- |
| `exports.lvl_rc:placeRCcar(data, slot)` | Places the RC from the used item |
| `exports.lvl_rc:useController()` | Opens the controller |
| `exports.lvl_rc:placeChargeBox()` | Places a charging box from the used item |
| `exports.lvl_rc:isControlling()` | Client. `true` while the player controls an RC |
| `exports.lvl_rc:getActiveRC()` | Client. The RC the player controls: `id`, `label`, `item`, `type` (`car` or `drone`), `battery`, `health`, `entity`, or `nil` |
| `exports.lvl_rc:stopControl()` | Client. Disconnects the player from the RC, for example when cuffed or dead |
| `exports.lvl_rc:getPlacedRC(source)` | Server. List of the player's placed RC: `id`, `label`, `item`, `battery`, `health` |
