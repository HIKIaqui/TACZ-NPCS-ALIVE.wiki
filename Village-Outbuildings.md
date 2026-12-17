# Villages, shared storage and production

**Additional village patch for 2.8.0 (not in main at deb1797).** This page describes the follow-up village patch supplied for local testing. Apply it to the base version before using the fields on this page. The [base settlements guide](Settlements) and [structure creation guide](Creating-Settlement-Structures) cover the housing features already on main.

The patch groups nearby same-faction houses into one village. Residents share a storage room, a tree farm and a crop farm. They can help build the same projects, draw construction supplies from shared storage and deposit unused building materials.

## Village territory

- Houses in the same dimension and faction join a nearby village within 40 blocks of the first house's origin. A village has a separate capacity and waiting queue for each house, but one shared building of each support type.
- All structure templates are limited to 15 × 15 blocks horizontally. Reserved plots keep centers at least 15 blocks apart along at least one horizontal axis. Small initial buildings commonly start 20 blocks apart to allow later expansions from their original corners.
- This separation also applies to other factions. The village cannot force chunks to load or prevent players from placing blocks in its reserved area. Loaded, dry ground and reachable work positions are still required.
- Shallow terrain corrections can use dirt. Large changes to terrain or conflicting buildings can stop construction.
- If all current houses are full and no further housing upgrade is available, compatible builders may construct another house. An existing waiting NPC can be assigned to another house with room.
- Existing housing records are migrated to villages without discarding residents or unfinished work. Back up the world before migration.

## Default support buildings

The built-in demonstration templates are distributed in the mod's datapack resources and use oak planks as their construction material.

| Profile file in NpcSchematicsConfig | Type | Default output |
| --- | --- | --- |
| `sala_de_baus.json` | `storage` | Four normal chests, shared by the village |
| `plantacao_de_arvores.json` | `tree_farm` | 8 oak logs per day |
| `horta.json` | `farm` | 8 wheat, 4 wheat seeds and 4 carrots per day |

The default support profiles require the `villagers` faction and have no loadout filter. With at least one admitted resident, the village can start support projects. It builds storage before the production buildings. The new examples are installed once in older configuration directories without overwriting existing files or adding a duplicate support type. The marker `.outbuildings-v1` prevents the examples from returning each time the server starts after the initial migration.

## Shared inventory

NPCs use their own cargo and check the village's storage for required materials or logs that can become required planks before harvesting more resources. They walk to the chest to withdraw construction supplies and deposit relevant surplus. Personal equipment, currency, customized or protected items, and separate follower deliveries are not ordinary surplus. An injured NPC without food can also fetch food for resting.

The storage room uses only ordinary `minecraft:chest` blocks at the positions in its completed registered template. Unrelated player chests outside the room are not included. Inaccessible, locked, not-yet-generated loot containers, and double chests joined to an external half are excluded. Restore a removed chest to its original position to make it eligible again.

## Daily production

Each completed production building creates its configured item batch at the next dawn and once per subsequent Overworld day while the village has residents. There is no simulated worker tending every crop or chopping and regrowing every tree. The schematic represents its activity; actual harvest blocks need not regrow for this system to produce. Production remains tied to the registered completed project even if the scenery is later broken.

Outputs are inserted into the village's valid, loaded storage chests. If storage is full, unavailable or unloaded, undelivered amounts are recorded and retried. Saving and reopening preserves them. Sleeping advances the day and is useful for testing. The farm and orchard produce real items; the planned abstract resource and workforce economy is not implemented by this patch.

This is separate from [follower farming and scavenging](Farming-and-Scavenging). Orders to a player-owned follower do not configure village production.

## Add a custom support building

Export a vanilla structure NBT as in [creating settlement structures](Creating-Settlement-Structures). The same profile path, ID scheme, material substitutions and faction/loadout filters apply. Keep the footprint within 15 × 15. Use `type: "storage"` and at least one normal chest for a warehouse. Use `tree_farm` and `farm` for automatic production; arbitrary new type strings do not add new behavior.

The following is the bundled crop farm profile. Change the template ID and the profile ID to use a different NBT and profile, and move the competing default profile out of the active config directory if you want to test your new one exclusively.

```json
{
  "id": "tacznpcs:horta",
  "template": "tacznpcs:npc/horta",
  "type": "farm",
  "factions": ["villagers"],
  "capacity": 0,
  "minResidents": 1,
  "defaultMaterial": "minecraft:oak_planks",
  "dailyProduction": {
    "minecraft:wheat": 8,
    "minecraft:wheat_seeds": 4,
    "minecraft:carrot": 4
  }
}
```

| Field | Meaning |
| --- | --- |
| `capacity` | Housing capacity; omit or use 0 for a support building. |
| `minResidents` | Minimum admitted residents across all village houses, integer at least 1 (default 1). Only support buildings accept this setting. |
| `dailyProduction` | Item ID → amount per day; only `farm` and `tree_farm` accept it. Up to 32 registered items, integer amounts 0–4096. Zero disables that output. |
| `upgradesTo` | IDs of compatible next-stage profiles. For support buildings, the target must keep the same type and all existing chest positions, and strictly increase `minResidents`. The village population must meet the new threshold. Housing still uses increasing capacity and preserved bed positions. All upgrade links preserve earlier bed-head positions. |

Production amounts are read from the active profile for the next daily batch. Editing only the production quantities is a JSON reload; changing NBT requires the vanilla resource reload first. The three bundled support buildings have only their initial stage. You can define further stages by adding your own profiles and templates. Preserve the original corner, beds and chests across upgrades.

## Test production and storage

1. Load a world with a working village and enough room for the three support buildings. Ensure NPC block changes are allowed.
2. Run `/tacznpcs_settlements`. In the village patch the output includes the village's faction, houses, resident count, support buildings, coordinates, current projects and pending deliveries.
3. Once the room and farms are complete, check the chests, sleep until morning and check again.
4. Fill the storage, advance the day, then free space. With the storage loaded, pending items are retried periodically (within about five seconds of normal game ticks).
5. For an NBT change, run `/reload`, wait for it to complete, then run `/tacznpcs_reload`. A profile error retains the previous valid settings.

---

[Home](Home) · [Settlements](Settlements) · [Creating settlement structures](Creating-Settlement-Structures)
