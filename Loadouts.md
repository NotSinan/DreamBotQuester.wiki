This page is directed towards developers / scripters who are interested in collaborating on this project. Our Loadouts classes extend the standard DreamBot API and are designed to make it easier while defining and fulfilling loadouts in a script.

_LoadoutItem_

A LoadoutItem represents an item that should be placed in the Inventory. It is instantiated via:
`new LoadoutItem("Item name", 2)` 
where "Item name" is the item name, and 2 is the quantity that should be placed in the inventory. 
The default LoadoutItem is unnoted. To make a noted LoadoutItem, add a 3rd boolean parameter to the instantiation:
`new LoadoutItem("Item name", 2, true)` 
alternatively, operate on a LoadoutItem:
`loadoutItem.setNoted(true);`

_InventoryLoadout_

An InventoryLoadout represents a list of LoadoutItems. It is instantiated via:
`InventoryLoadout(LoadoutItem... items)`
And can add items to an InventoryLoadout after instantiation:
`inventoryLoadout.addItem(LoadoutItem... items)`
To check if an InventoryLoadout is optionally fulfilled, meaning that any items could be missing and still considered fulfilled, but any extra items would be deposited, call the boolean method:
`inventoryLoadout.isFulfilled()`
To execute a fulfillment of an InventoryLoadout, call the void method:
`inventoryLoadout.fulfill()`
The fulfillment takes 90s to open a bank, then another 90s to deposit any extra items and withdraw any found items in bank in the appropriate quantity and noted form, and returns when nothing more to withdraw.

_EquipmentItem_

An EquipmentItem represents an item to be equipped. It is referenced in the StandardMeleeArmour class to create the basic bronze-dragon armour sets, and is instantiated via:
`EquipmentItem(String equipmentName, EquipmentSlot equipmentSlot, int attLvl, int strLvl, int defLvl, Condition otherCondition)` 
where the additional requirements parameters are used to determine whether the items can be worn. If there are no requirements, it can additionally be instantiated via:
`EquipmentItem(String equipmentName, EquipmentSlot equipmentSlot)`

_EquipmentLoadout_

An EquipmentLoadout represents a list of items to be equipped.
To check if an EquipmentLoadout is optionally fulfilled, meaning that any items could be missing and still considered fulfilled, but any extra items would be deposited, call the boolean method:
`equipmentLoadout.isFulfilled()`
To execute a fulfillment of an EquipmentLoadout, call the void method:
`equipmentLoadout.fulfill()`
The equipment fulfillment has 3 main steps: 
1) deposit any extra equipment and empty inventory
2) Convert EquipmentLoadout to unnoted InventoryLoadout and call fulfill method on it
3) Upon succesfully fulfilling the EquipmentLoadout as an InventoryLoadout, proceed to equip any items that can be equipped from the EquipmentLoadout

_Loadout_

A Loadout represents a simple combination of EquipmentLoadout and InventoryLoadout, which can both be null. The fulfill() and fulfilled() methods of a Loadout evaluate the respective methods of EquimentLoadout first, then InventoryLoadout. 


Example usage (Vampyre Slayer):
```
        EquipmentLoadout bestLoadout = StandardMeleeLoadouts.getBestOwnedMeleeGear();
        InventoryLoadout vampyreFightInventory = new InventoryLoadout();
        vampyreFightInventory.addItem(new LoadoutItem("Garlic", 1));
        vampyreFightInventory.addItem(new LoadoutItem("Stake", 1));
        vampyreFightInventory.addItem(new LoadoutItem("Hammer", 1));
        Food food = Food.getBestOwnedFood();
        if (food != null) {
            vampyreFightInventory.addItem(new LoadoutItem(food.foodName(), foodQty));
        }
        Loadout bestVampyreSetup = new Loadout(bestLoadout, vampyreFightInventory);
        if (!bestVampyreSetup.fulfilled()) {
            bestVampyreSetup.fulfill();
            return Timing.loopReturn();
        }


