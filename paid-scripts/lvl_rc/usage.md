# Usage

## How to use

1. Use an **RC item** to place it on the ground.
2. Target the RC (or walk up and press E in text UI mode): **Pick up** or **Options**.
3. Options: replace battery, repair, rename, colour and livery, install or remove camera, microphone and antenna.

**Replace battery** swaps in your best spare battery. If that spare has 95 % or less, you choose to take the battery out or swap it. Without a spare the battery is only taken out and the RC cannot be driven until you insert one.
4. Use the **controller** item, pick an RC from the list and drive or fly.

### RC car controls

| Key | Action |
| --- | --- |
| Arrows | Drive and steer |
| `Space` | Jump |
| `Shift` | Boost (costs battery) |
| `Q` | Horn |
| `L` | Lights |
| `G` | Camera on or off |
| `H` | Next camera mode |
| Mouse wheel | Camera zoom |
| `E` | Disconnect |

### Drone controls

| Key | Action |
| --- | --- |
| `W` `A` `S` `D` | Fly |
| `Space` / `Ctrl` | Up / down |
| Mouse | Look around |
| `Shift` | Faster |
| `L` | Spotlight (police drone) |
| Right mouse button | Lock the camera on the player in the crosshair, press again to unlock (police drone) |
| `H` | Next camera mode |
| Mouse wheel | Camera zoom |
| `E` | Disconnect and land |

All keys can be changed in `Config.Keys`. Leaving the signal range stops the RC, an empty battery or 0 % condition disconnects you.

### Identity scan

Drones with `scan = true` (the police drone) show a crosshair in the camera. Keep the crosshair on a player for 2 seconds (`Config.Scan.time`) and a card next to their head shows name, date of birth and gender (`Config.Scan.show`) and the distance. Only players within `Config.Scan.range` (15 m) are scanned, further away nothing is shown.

Press the lock key (right mouse button, `Config.Keys.lock`) to lock the camera on the player in the crosshair. The camera follows them until you press it again or they get out of range. Every scan is logged to the Discord webhook.

### Charging station

Target the station, **Insert battery** puts your emptiest battery in. You pay `Config.Chargers.price` per 1 % up front for the charge up to 100 %, and every slot shows that price. It charges in `Config.Chargers.fullChargeMinutes`, take it out from the same menu. You can take it out before it is full, it keeps the charge it has and the part that was not charged is refunded.

With `Config.Chargers.robbery` on, anyone with a crowbar can **Break open the station**. In the crowbar minigame hold Space (or the mouse button) and release it in the green zone, three slips and the crowbar fails. A successful break-in steals the batteries other players are charging there, or a few batteries from the station's stock when it is empty. Police get a dispatch alert and the station has a cooldown.

### Charging box

Players can buy an **RC Charging Box** and place it anywhere outside the no-place zones. Using the item starts a placement preview: aim with the mouse, rotate with the left and right arrow keys, `E` places it and `Backspace` cancels. A blue circle means the spot is valid, a red one means it is too far, in a no-place zone or too close to another charger. The keys are set in `Config.PlaceKeys`.

* **Charge batteries** (everyone): the same slot list as at public stations. Pick a free slot to insert your emptiest battery. Customers pay the price per 1 % up front for the charge up to 100 %. If they take the battery out early, the part that was not charged is refunded. The owner charges for free.
* **Manage charger** (owner only): withdraw the saved money (any amount), change the price per 1 %, rename the charger, show or hide its blip on the map for everyone, choose the electricity and pick the charger up.
* **Electricity**: on city power the owner pays a fee per 1 % charged, taken from the box earnings. A solar panel can be bought once and makes electricity free. Name and solar panel stay on the item when the box is picked up.

Boxes can be broken open with a crowbar too, with a much harder minigame (`Config.Chargers.robbery.box`). Boxes stay after a restart, settings are in `Config.Chargers.box`.

Public stations and boxes show the same slot list: free slots, your batteries with charge and time left, and slots used by other players. `perPlayer` limits how many batteries one player charges in one charger at the same time.

### Commands

| Command | |
| --- | --- |
| `/rcrecall` | Puts all your placed RC back into your inventory (cooldown) |
| `/rcrecall [id]` | Admin: the same for another player |

## Items

| Item | Use |
| --- | --- |
| `rcbandito`, `rcminitank` | RC cars |
| `rc_drone`, `rc_policedrone` | Drones (police drone is job locked) |
| `controller` | Opens the list of your placed RC |
| `rc_camera`, `rc_microphone`, `rc_antenna` | Parts, installed in Options |
| `rc_battery` | Swaps the battery, keeps its own charge |
| `rc_repairkit` | Repairs an RC to 100 % |
| `rc_chargebox` | Charging box players place themselves |

Exports for developers are on [Configuration](configuration.md#exports).
