# Usage

## Renting

1. Walk to a motel room door, or to the receptionist of an apartment building.
2. A vacant unit shows its type, price and picture. **Tour** takes you inside for 30 seconds.
3. **Rent**: pick the length (1 hour up to 14 days) and pay in cash or from the bank.
4. Inside: storage, wardrobe and the unit menu. At the door: lock, unlock, enter, extend.

## Unit menu

| Option | |
| --- | --- |
| Extend rent | Pay more time, a dirty unit adds a cleaning fee |
| Overview | Time left, paid until, dirt, who has access, payments |
| Cleaning | Dirt level, order a cleaner who comes and cleans the trash |
| Manage access | Give a player access with permissions: storage, wardrobe, extend, share |
| Key copy | With `Config.KeyItem` an item key, the lock can be changed to void old keys |
| Settings | Automatic renewal, end the rent |

## Dirt

Units get dirty over time. Trash props appear inside, walk up to them to pick them up. Order a cleaner and a maid comes, cleans and leaves. From 75% dirt an extension costs an extra fee.

## Owning a property

Properties with a sale price can be bought at the reception. The owner and staff manage unit prices, the owner hires staff, withdraws the balance and can sell the property back to the city. Rent goes to the owner minus the city tax.

## Police

With the `police_ram` item police can breach a locked door and seal the unit. A sealed unit cannot be entered by anyone until it is unsealed.

## Admin

`/moteladmin` (lvl\_core admin groups or `add_ace group.admin lvl.admin allow`):

* **Properties**: search by name, owner, tenant or unit number, filter by type, free units or for sale. Create a motel or apartment building, set the reception and the owner, add units at the door or by count, delete.
* **Units**: tenant, time left, dirt, access. Add hours, clean, unlock, unseal, evict, teleport.
* **Interiors**: visit an interior and save the entrance, storage, wardrobe and trash spots at your position.
