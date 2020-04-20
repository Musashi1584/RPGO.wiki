**Mutually Exclusive Specializations**

Each spec can have an array of specializations it is not compatible with. 

```
[Gunner X2UniversalSoldierClassInfo]
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(cannon), InventorySlots=(eInvSlot_PrimaryWeapon), MutuallyExclusiveSpecs[0]="Infantry")

[Infantry X2UniversalSoldierClassInfo]
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(rifle), InventorySlots=(eInvSlot_PrimaryWeapon), MutuallyExclusiveSpecs[0]="Gunner")
```

When the mod considers adding a Secondary or a Complementary spec, it will first check if the soldier has any of the specs that this spec has marked as mutually exclusive. 

For example, Infantry's Light 'Em Up perk is restricted from functioning with Cannons, so there's potentially some merit in marking Gunner and Infantry as mutually exclusive, so that primary Gunners cannot get Infantry complementary and vice versa.