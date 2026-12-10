# Usage

## Commands and controls

| Command / key      | What it does                                                                  |
| ------------------ | ----------------------------------------------------------------------------- |
| `F7`               | Opens CarPlay in a vehicle. Players can change the key in FiveM key bindings. |
| `/carradio`        | Same as the key                                                               |
| `/carvolume 0-100` | Your own volume of car music, saved per player                                |
| `/streamermode`    | xSound streamer mode, mutes all music just for you                            |

## Apps

| App       |                                                                    |
| --------- | ------------------------------------------------------------------ |
| Music     | Search, paste a YouTube or Spotify link, queue, repeat, volume     |
| Radio     | GTA stations, plays the in-game radio of the car                   |
| Playlists | Save tracks, share a playlist by code                              |
| Map       | Drag, zoom, click to set a destination                             |
| Places    | Your saved places and the nearest services                         |
| Vehicle   | Windows, doors, hood, trunk, lights, indicators, lock, roof, tyres |
| Drive     | Autopilot and cruise control                                       |

Only the driver controls the vehicle, autopilot and cruise control. Passengers can roll their own window and use music.

## Exports

### Client

| Export                                                                  | Returns                                                         |
| ----------------------------------------------------------------------- | --------------------------------------------------------------- |
| `exports.lvl_carradio:isOpen()`                                         | `true` when the CarRadio screen is open                         |
| `exports.lvl_carradio:open()`                                           | Opens CarRadio in the current vehicle                           |
| `exports.lvl_carradio:close()`                                          | Closes CarRadio                                                 |
| `exports.lvl_carradio:getNowPlaying(vehicle?)`                          | What plays in the vehicle (default your current one), see below |
| `exports.lvl_carradio:isAutopilotActive()`                              | `true` while autopilot drives                                   |
| `exports.lvl_carradio:stopAutopilot()`                                  | Turns autopilot off                                             |
| `exports.lvl_carradio:isCruiseActive()`                                 | `true` while cruise control is on                               |
| `exports.lvl_carradio:stopCruise()`                                     | Turns cruise control off                                        |
| `exports.lvl_carradio:getStreamerMode()`, `setStreamerMode(state)`      | Streamer mode                                                   |
| `exports.lvl_carradio:getPersonalVolume()`, `setPersonalVolume(volume)` | Personal music volume (0-100)                                   |

### Server

| Export                                        | Returns                                                                       |
| --------------------------------------------- | ----------------------------------------------------------------------------- |
| `exports.lvl_carradio:getNowPlaying(vehicle)` | What plays in the vehicle (entity or network id), see below                   |
| `exports.lvl_carradio:stopMusic(vehicle)`     | Stops the music queue in the vehicle, returns `true` if something was stopped |

`getNowPlaying` returns `nil` when nothing plays, otherwise one of:

```lua
{ type = 'music', title = 'Song', artist = 'Artist', image = 'https://...', duration = 215, playing = true, volume = 35 }
{ type = 'station', station = 'RADIO_03_HIPHOP_NEW' }
```

### Examples

```lua
-- close CarPlay when a player gets cuffed
exports.lvl_carradio:close()

-- stop music in a vehicle that gets impounded (server)
exports.lvl_carradio:stopMusic(vehicle)
```

### Events

`lvl_carradio:cruise` (client) fires when cruise control turns on or off, for example for a HUD.
