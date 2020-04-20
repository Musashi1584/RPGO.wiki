**Forced Complementary Specializations**

Each specialization can have an array of  `ForceComplementarySpecializations`  configured. When a specialization is assigned to a soldier, all of the specs that are configured as forced complementary specs will also be granted to the soldier.

For example, this is used for the Biotic specializations. If the soldier is assigned one of the Biotic specs, they will automatically receive the two other Biotic specs. Note that these specs are configured only for the secondary slot, so the soldier will never receive them as primary.

```
[Tactician X2UniversalSoldierClassInfo]
+ForceComplementarySpecializations=Adept
+ForceComplementarySpecializations=Vanguard
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(bioamp), InventorySlots=(eInvSlot_SecondaryWeapon), iWeightSecondary=1)

[Adept X2UniversalSoldierClassInfo]
+ForceComplementarySpecializations=Tactician
+ForceComplementarySpecializations=Vanguard
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(bioamp), InventorySlots=(eInvSlot_SecondaryWeapon), iWeightSecondary=1)

[Vanguard X2UniversalSoldierClassInfo]
+ForceComplementarySpecializations=Adept
+ForceComplementarySpecializations=Tactician
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(bioamp), InventorySlots=(eInvSlot_SecondaryWeapon), iWeightSecondary=1)
```

Forced complementary specs do not interact with Weapon Restrictions, meaning they are treated the same as true complementary specializations.

Forced complementary specs count against the total number of specs a soldier can have.

For example, with default config a soldier can have up to three specs in total.

So if the soldier receive a primary spec, a biotic secondary spec, which will also auto-grant two additional forced complementary specs, the soldier will have four specs in total. 

Since 4 > 3, the soldier will then *not* receive any additional random complementary specializations. 