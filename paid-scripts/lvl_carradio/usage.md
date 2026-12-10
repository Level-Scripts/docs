# Usage

### Commands and controls

| Command / key      | What it does                                                                   |
| ------------------ | ------------------------------------------------------------------------------ |
| `F7`               | Opens CarRadio in a vehicle. Players can change the key in FiveM key bindings. |
| `/carradio`        | Same as the key                                                                |
| `/carvolume 0-100` | Your own volume of car music, saved per player                                 |
| `/streamermode`    | Streamer mode, mutes all music just for you                                    |

### Apps

<table data-search="false"><thead><tr><th>App</th><th></th></tr></thead><tbody><tr><td>Music</td><td>Search, queue, repeat, volume</td></tr><tr><td>Radio</td><td>GTA stations, plays the in-game radio of the car</td></tr><tr><td>Playlists</td><td>Save tracks, share a playlist by code</td></tr><tr><td>Map</td><td>Drag, zoom, click to set a destination</td></tr><tr><td>Places</td><td>Your saved places and the nearest services</td></tr><tr><td>Vehicle</td><td>Windows, doors, hood, trunk, lights, indicators, lock, roof, tyres</td></tr><tr><td>Drive</td><td>Autopilot and cruise control</td></tr></tbody></table>

Only the driver controls the vehicle, autopilot and cruise control. Passengers can roll their own window and use music.

### Exports

#### Client

<table data-search="false"><thead><tr><th>Export</th><th>Returns</th></tr></thead><tbody><tr><td><code>exports.lvl_carradio:isOpen()</code></td><td><code>true</code> when the CarRadio screen is open</td></tr><tr><td><code>exports.lvl_carradio:open()</code></td><td>Opens CarRadio in the current vehicle</td></tr><tr><td><code>exports.lvl_carradio:close()</code></td><td>Closes CarRadio</td></tr><tr><td><code>exports.lvl_carradio:getNowPlaying(vehicle?)</code></td><td>What plays in the vehicle (default your current one), see below</td></tr><tr><td><code>exports.lvl_carradio:isAutopilotActive()</code></td><td><code>true</code> while autopilot drives</td></tr><tr><td><code>exports.lvl_carradio:stopAutopilot()</code></td><td>Turns autopilot off</td></tr><tr><td><code>exports.lvl_carradio:isCruiseActive()</code></td><td><code>true</code> while cruise control is on</td></tr><tr><td><code>exports.lvl_carradio:stopCruise()</code></td><td>Turns cruise control off</td></tr><tr><td><code>exports.lvl_carradio:getStreamerMode()</code>, <code>setStreamerMode(state)</code></td><td>Streamer mode</td></tr><tr><td><code>exports.lvl_carradio:getPersonalVolume()</code>, <code>setPersonalVolume(volume)</code></td><td>Personal music volume (0-100)</td></tr><tr><td><code>exports.lvl_carradio:setStreamerMode(true/false)</code></td><td>Turn off or on streamer mode</td></tr></tbody></table>

#### Server

| Export                                        | Returns                                                                       |
| --------------------------------------------- | ----------------------------------------------------------------------------- |
| `exports.lvl_carradio:getNowPlaying(vehicle)` | What plays in the vehicle (entity or network id), see below                   |
| `exports.lvl_carradio:stopMusic(vehicle)`     | Stops the music queue in the vehicle, returns `true` if something was stopped |

`getNowPlaying` returns `nil` when nothing plays, otherwise one of:

```lua
{ type = 'music', title = 'Song', artist = 'Artist', image = 'https://...', duration = 215, playing = true, volume = 35 }
{ type = 'station', station = 'RADIO_03_HIPHOP_NEW' }
```

#### Examples

```lua
-- close CarPlay when a player gets cuffed
exports.lvl_carradio:close()

-- stop music in a vehicle that gets impounded (server)
exports.lvl_carradio:stopMusic(vehicle)
```

#### Events

`lvl_carradio:cruise` (client) fires when cruise control turns on or off, for example for a HUD.
