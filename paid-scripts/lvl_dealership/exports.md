# Exports

Use these exports from your own scripts. `dealerId` is the dealership ID shown in `/dealeradmin`. Models are spawn names in lower case, for example `sultan`.

## Server

| Export | Returns |
| --- | --- |
| `getDealerships()` | List of all dealerships: `{ id, label, mode, garage, job, coords }` |
| `getDealership(dealerId)` | One dealership in the same format, or `nil` |
| `getVehicles(dealerId)` | Vehicles in the catalog (`id, model, label, brand, category, price, stock, images, used, plate, ...`) |
| `findVehicle(model)` | Every dealership that sells this model: `{ dealer, id, label, price, stock, used, plate }` |
| `getStock(dealerId, model)` | Stock of a new model, `-1` if unlimited, `0` if not sold there |
| `addStock(dealerId, model, amount)` | Adds stock (a negative amount removes it). Returns `true` on success. Ready reservations are filled automatically |
| `setPrice(dealerId, vehicleId, price)` | Sets the sale price of a catalog vehicle. Returns `true` on success |
| `getPlayerDealership(source)` | `dealerId, isBoss` of the dealership the player works for, or `nil` |
| `isStaff(source, dealerId?)` | `true` if the player works there. Without `dealerId`, at any dealership |
| `isBoss(source, dealerId?)` | `true` if the player has a boss grade there |
| `getLoans(source or identifier)` | Active loans: `{ id, dealer_id, plate, label, amount, payments_left, payments_total, missed, next_payment }` |
| `getLoan(plate)` | The loan on a plate, or `nil` |
| `getVehicleHistory(plate)` | `{ known, owners, financed, repossessed, first, events }` |

```lua
local dealerId, isBoss = exports.lvl_dealership:getPlayerDealership(source)
if dealerId then
    exports.lvl_dealership:addStock(dealerId, 'sultan', 2)
end

if exports.lvl_dealership:getLoan(plate) then
    -- the car is not paid off yet
end
```

## Server event

`lvl_dealership:vehicleBought` fires after every purchase.

```lua
AddEventHandler('lvl_dealership:vehicleBought', function(source, data)
    -- data = { dealer, vehicle, model, label, plate, price, paid, method, used }
    -- method = 'cash', 'bank', 'currency' or 'finance'
end)
```

## Client

| Export | Returns |
| --- | --- |
| `isOpen()` | `true` while the dealership tablet is open |
| `isTestDriving()` | `true` during a test drive |
| `getNearestDealership(maxDistance?)` | `dealerId, distance, label` of the closest dealership, or `nil` |
| `openDealership(dealerId)` | Opens the shop if the player stands at the dealer or the showroom |
| `closeDealership()` | Closes the tablet |

```lua
local dealerId, distance = exports.lvl_dealership:getNearestDealership(5.0)
if dealerId then
    exports.lvl_dealership:openDealership(dealerId)
end
```
