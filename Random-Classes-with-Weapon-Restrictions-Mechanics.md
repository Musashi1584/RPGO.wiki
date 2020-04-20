**Random Classes with Weapon Restrictions Mechanics**

When the RPGO soldier is first promoted to squaddie, they will receive several random specializations (specs). During the randomization process the mod will look at the additional optional meta information about specs, which describes what this spec is about. For example, Hacker is a specialization that allows using Gremlins in Secondary Weapon Slot.

The first to roll is the Primary spec. A spec can be rolled as a Primary if it allows at least one weapon category and is marked as using the Primary Weapon slot:

`[Assault X2UniversalSoldierClassInfo]
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(shotgun), InventorySlots=(eInvSlot_PrimaryWeapon))`

Then the mod rolls a random secondary spec. Similarly, a spec can be rolled as Secondary if it allows at least one weapon category and is marked as using the Secondary Weapon slot:

`[Hacker X2UniversalSoldierClassInfo]
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(gremlin), InventorySlots=(eInvSlot_SecondaryWeapon))`

Some specializations can become both primary or secondary, for example:

`[Ranger X2UniversalSoldierClassInfo]
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(sword, combatknife), InventorySlots=(eInvSlot_PrimaryWeapon, eInvSlot_SecondaryWeapon))`

It's important to realize that normally a spec allows using its configured Weapon Categories only in the slot the spec was assigned to. For example, if this Ranger spec is assigned as the primary spec, it will allow using swords and combat knives only in the primary weapon slot. While another soldier that receives Ranger as a secondary spec will be able to use these weapons only in the secondary weapon slot.

A notable exception from this rule are Dual Wield specs - they will allow using their weapon categories in any slot. This is necessary to handle specializations that cannot function without dual wielding, such as Akimbo. 

`[DP_GunFu X2UniversalSoldierClassInfo]
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(pistol), InventorySlots=(eInvSlot_PrimaryWeapon), bDualWield=true)`

Any soldier with this Akimbo spec will be allowed to use pistols in both primary and secondary weapon slots. Note how the spec doesn't even need to mention the secondary weapon slot.

If a soldier has a Dual Wield primary spec, they do not get Secondary specs. It will be as if the soldier's primary spec is also the secondary spec.

Dual Wield specs themselves, however, *can* become secondary specs to primary specs that share at least one weapon category with them. 

`[Gunslinger X2UniversalSoldierClassInfo]
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(pistol, sidearm), InventorySlots=(eInvSlot_PrimaryWeapon, eInvSlot_SecondaryWeapon))`

If the soldier has Gunslinger as their primary specialization, they will be able to get the Akimbo spec as a secondary spec. 

We also use this interaction to allow certain specs to only ever be picked as a secondary to another specific specs. 

`[MZChemthrowerOffense X2UniversalSoldierClassInfo]
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(chemthrower), InventorySlots=(eInvSlot_PrimaryWeapon))`

`[MZChemthrowerCanister X2UniversalSoldierClassInfo]
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(chemthrower, canister), InventorySlots=(eInvSlot_PrimaryWeapon), iWeightPrimary=0, iWeightComplementary=0, iWeightSecondary=8, bDualWield=true)`

For example, these specs are from Mitzruti's **Immolator + Chemthrower Abilities** mod. The Chemthrower spec is a generic primary spec that allows using chemthrowers in the primary weapon slot. It will work fine alongside any secondary spec.

The Canister spec allows using special fuel canisters in the secondary weapon slot that provide additional features for the chemthrower. This spec requires the primary chemthrower spec in order to function. So we configure it as a Dual Wield spec, and set its Primary and Complementary Weights to zero, ensuring the spec will never be randomly picked as a primary or a complementary spec. The fact that it is marked as a Dual Wield spec allows the mod to select it as a secondary spec for the Chemthrower primary spec, because they share the "chemthrower" weapon category. And the weights ensure it will never be picked for anything else.

The only side effect of this interaction is that it will technically allow using both 'canister' and 'chemthrower' weapon categories in both primary and secondary weapon slots, though in this case it's not a problem, since there are no primary canisters and no secondary chemthrowers.
