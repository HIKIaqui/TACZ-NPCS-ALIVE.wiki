# Configuration menu

From the Minecraft **main menu**, open **Mods**, select **TacZ: NPCs** and click **Config**. The screen saves to the current instance's `config/` directory. To change a dedicated server, edit its [configuration files](Configuration-Map) and run `/tacznpcs_reload` there.

1. Choose **Global** for instance-wide defaults or **Faction** for the loadouts assigned to that faction. Faction scope shows settings with loadout overrides. An inherited value follows the global setting, and mixed values indicate that the faction's loadouts currently differ.
2. Choose a tab and open its subsections. For instance, **NPC behavior** contains **Combat awareness**, which in turn contains **Field of view**, **Target search** and **Ally alerts**.
3. Hover over a setting for its description. Supported settings include switches, numbers and text. Edit arrays, loadout definitions and dialogue graphs in their JSON files.
4. Click **Save** before opening your world.

## Restore default values

Click **Reset to Default Values**, confirm, then click **Save**. The reset applies to the whole tab for the selected scope, including settings in its subsections.

| Scope | What the reset changes |
| --- | --- |
| Global | Restores the tab's global values, including lists and rules managed in JSON. |
| Faction | Restores the mod's loadout defaults in that tab for the selected faction. Loadouts without a built-in override inherit the current global value. |

## Edit modifiers for a specific weapon

Open **NPC behavior → Combat → Modifiers by weapon → Add weapon** and enter a TaCZ GunId from your gunpack. The list comes from existing config entries. `tacz:minigun` is an example ID.

Use **Remove weapon modifiers** on an entry, confirm and save. Removing it in faction scope clears those loadouts' overrides, so they inherit the global entry if one exists.

[Weapon modifiers](Weapon-Modifiers) explains the percentage fields.

---

[Home](Home) · [Configuration map](Configuration-Map) · [Troubleshooting](Troubleshooting-and-Migration)
