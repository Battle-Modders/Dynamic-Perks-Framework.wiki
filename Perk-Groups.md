# Submodding

- Existing Perk Groups can be modified by using the `::DynamicPerks.PerkGroups.findById( _perkGroupId )` function.
- This is best queued in the `QueueBucket.AfterHooks` to make sure that the Perk Groups were already instantiated by the other mod.

## Example

When using Modern Hooks it is recommended to queue our modifications the following way
```
::ExampleMod.HooksMod.queue(">mod_reforged", function() {
	// Our Modifications
}, ::Hooks.QueueBucket.AfterHooks);
```

This will remove the vanilla perk **Bags and Belts** from the custom Perk Group **Laborer**

```::DynamicPerks.PerkGroups.findById("pg.rf_laborer").removePerk("perk.bags_and_belts");```

This will add the perk **Bags and Belts** to the Perk Group **Light Armor** and remove **Dodge** from it

```
local pgLightArmorGroup = ::DynamicPerks.PerkGroups.findById("pg.rf_light_armor");
pgLightArmorGroup.addPerk("perk.bags_and_belts", 1);	// Add Bags and Belts into the first Tier
pgLightArmorGroup.removePerk("perk.dodge");	// Remove Dodge
```

### Perk Group Tooltips

In order to update the Tooltips on Perks we added or removed from Groups we need to call `addPerkGroupToTooltips` a single time after we are done with all our modifications.

```::DynamicPerks.addPerkGroupToTooltips();```

