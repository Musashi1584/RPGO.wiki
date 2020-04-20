**Complementary Specializations**

With default configuration of Random Classes, each soldier receives at least 3 specializations: one Primary, one Secondary and one Complementary. The above explains the interactions of the Primary and Secondary specs, and if you thought this was complicated, get ready for a ride. 

Complementary specs are additional specs that provide more perks to choose from, but do not open access to any additional weapon categories. 

For example, if the soldier has Assault as their primary spec and a Sniper as their complementary, they will be able to use a shotgun in the primary weapon slot, and get the Steady Hands perk from the Sniper spec to boost Aim and Crit while stationary.

And if the Soldier has Sniper as their primary spec and Assault as complementary, they will be able to use a sniper rifle in the primary weapon slot, and get Rapid Fire perk to fire two shots back to back.

Great for variety. However, in order to ensure the maximum number of potential combinations, the system that determines which specs can become complementary to what specs has to be fairly complicated.

When picking complementary specs, the mod looks at the soldier's Primary and Secondary specs it has picked just a few moments earlier.

A spec can become complementary if:

1) If the primary or the secondary spec shares at least one weapon category and the slot with the spec. For example, Hacker and Medic an become complementary to each other, since they both allow using a Gremlin in the secondary weapon slot:

`[Hacker X2UniversalSoldierClassInfo]
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(gremlin), InventorySlots=(eInvSlot_SecondaryWeapon))`

`[Medic X2UniversalSoldierClassInfo]
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(gremlin), InventorySlots=(eInvSlot_SecondaryWeapon))`

2) If this spec is Dual Wield, it can become a complementary spec to another Dual Wield spec, if it was assigned to the soldier as their primary spec, and they share at least one weapon category. For example, both Akimbo specs can become complementary to each other, because they both are marked as Dual Wield and they share the 'pistol' category:

`[DP_GunFu X2UniversalSoldierClassInfo]
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(pistol), InventorySlots=(eInvSlot_PrimaryWeapon), bDualWield=true, bCantBeComplementary=true)`

`[DP_Scrapper X2UniversalSoldierClassInfo]
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(pistol), InventorySlots=(eInvSlot_PrimaryWeapon), bDualWield=true, bCantBeComplementary=true)`

Note that this happens even though both specs are marked as `bCantBeComplementary`. This is necessary so that they can't become complementary to non-Dual Wield specs. This is the only exception where `bCantBeComplementary` is disrespected. If you need to absolutely block a spec from ever becoming complementary, you can do it by setting `iWeightComplementary = 0`.

3) If at least one additional marker matches. For now the markers include:

`bUniversal` - if this is true, this spec can become complementary to any other combination of specs, because its perks don't depend on any equipment, or they depend on the equipment carried in utility slots.

`[Scout X2UniversalSoldierClassInfo]
SpecializationMetaInfo = (bUseForRandomClasses=true, AllowedWeaponCategories=(vektor_rifle), InventorySlots=(eInvSlot_PrimaryWeapon), bShoot=true, bUniversal=true)`

`bShoot` - any spec that has this set to true can become complementary to any other spec that has this set to true. The general idea is to mark the spec as "having to do with shooting a weapon" without having to mention specific compatible weapon categories by name.

`bMelee` - similar to bShoot. Marks the specs as requiring a generic "melee weapon" so they can become complementary to each other.

There are more markers: `bGremlin` and `bPsionic`, but they are somewhat redundant, since the only Gremlin-like weapon category is the gremlin, and `psiamp` is the only Psi Amp-like weapon, so just using the allowed weapon categories to determine whether a spec can become complementary or not should be enough.