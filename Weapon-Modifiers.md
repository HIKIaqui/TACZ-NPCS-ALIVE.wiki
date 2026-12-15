# Weapon-specific percentage modifiers

**File:** `tacznpc_behavior.json` → `combat.weaponModifiers`. The same map is allowed inside a loadout's combat section.

```json
{
    "combat": {
        "weaponModifiers": {
            "tacz:minigun": {
                "burstShotsPercent":500,
                "shotIntervalTicksPercent":25
            }
        }
    }
}
```

This example adds custom modifiers for `tacz:minigun`. The built-in map in 2.7.1 is empty, and a missing modifier uses 100%. Existing config files keep their explicit GunId entries.

Use a **TaCZ GunId**, not the generic item ID. A minigun and M249 can both use `tacz:modern_kinetic_gun` as their item while requiring different firing behavior.

| Key | Neutral value | Multiplies |
| --- | --- | --- |
| aimDistancePercent | 100 | NPC ADS threshold |
| baseAimErrorDegreesPercent | 100 | Base angular error |
| accuracyByDistancePercent | 100 | Interpolated curve spread; does not move distance points |
| shotIntervalTicksPercent | 100 | Sampled extra shot delay |
| burstShotsPercent | 100 | Sampled burst count |
| burstPauseTicksPercent | 100 | Sampled burst pause |

100 means x1, 500 means x5, 25 means x0.25. These are percentages **of** the original, not percentage increases. Accepted values are finite 0–10000, including decimals.

The category/loadout base is resolved and sampled first. A base burst of 1/2/3 with 500% becomes 5/10/15, preserving the original discrete choices. It is not a new uniform range from 5 through 15.

Counts/times round to the nearest integer, halves upward. Bursts keep at least one shot; delays can reach zero. Zero burst percent does not disable firing. Larger scaled results are not clipped to the original base-range maximum.

A loadout replaces only the percentages it supplies; it does not multiply the global percentage a second time:

```json
{
    "loadouts": {
        "guard": {
            "combat": {
                "weaponModifiers": {
                    "tacz:minigun": {
                        "burstShotsPercent":700
                    }
                }
            }
        }
    }
}
```

With both examples applied, the guard gets x7 burst count and inherits the global 25% shot interval. Set a field to 100 to neutralize an inherited percentage for that loadout. Remove the global GunId entry to clear its global modifiers.

To add or remove a GunId from the main menu, see [Configuration menu](Configuration-Menu#edit-modifiers-for-a-specific-weapon).

GunId keys must be valid lowercase namespaced resource IDs (at most 256 characters). At most 1024 modifier entries may be supplied in one map. A syntactically valid ID still needs a matching installed gun to have any effect.

Changing a modifier affects future samples; an in-progress burst is not retroactively resized. Switching guns uses the current gun's ID. Percentages do not permanently modify dropped gun stacks or the player's weapons.

---

[Home](Home) · [Configuration map](Configuration-Map) · [Troubleshooting](Troubleshooting-and-Migration)
