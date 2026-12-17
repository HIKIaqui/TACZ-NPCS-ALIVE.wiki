# Loadouts and equipment

**File:** `tacznpc_loadouts.json`. Each root property defines one loadout. Use the exact same ID in the other systems.

| Field | Default when omitted | Meaning |
| --- | --- | --- |
| faction | Loadout ID | Player reputation group and NPC faction identity |
| relations | Empty map (neutral) | Directed opinions of other loadouts, factions or mob categories |
| names | Empty list | Random display-name alternatives |
| primary / secondary | No item | Main-hand/offhand starting equipment |
| helmet / chestplate / leggings / boots | No item | Starting armor entries |
| skin | Built-in default skin | One object or a list of objects with id and optional slim=false |
| equipment.table | Empty loot table | Minecraft equipment loot-table ID |
| equipment.dropChances | Legacy slot map | Parsed for equipment compatibility; current NPC death handling drops cargo/equipment under world loot rules |

Equipment slot entries accept:

| Prefix | Example | Meaning |
| --- | --- | --- |
| None | minecraft:iron_helmet | Registered item |
| % | %tacz:ak47 | TaCZ GunId; creates a gun stack |
| # | #minecraft:swords | Select an item from an item tag |
| $ | $minecraft:chests/simple_dungeon | Resolve a Minecraft loot table from installed data packs |

Equipment loot tables and `tacznpc_loot/` are different: the latter generates offline cargo. Empty tags or unknown assets will not magically produce equipment. The gun model must exist in the installed gunpack.

```json
{
  "guard": {
    "faction": "settlers",
    "relations": {
      "settlers": 50,
      "raiders": -100,
      "monster": -100
    },
    "names": ["Morgan", "Robin"],
    "primary": "%tacz:ak47",
    "helmet": "minecraft:iron_helmet",
    "skin": {"id": "textures/entity/player/wide/steve.png", "slim": false}
  }
}
```

The example uses the built-in default skin path. You can omit skin for that same default. Custom skins require a matching client resource.

Starting equipment is initialized for a fresh template. Reloading is not an instruction to replace every existing NPC's gear or reroll its name. Existing NPCs retain their saved equipment and inventory; use a fresh summon when testing starting gear.

Use `/summon tacznpcs:npc ~ ~ ~ {template:"guard"}` to test. NPC entity type is always `tacznpcs:npc`; a loadout is not a separate entity registry ID.

See [relations](Factions-and-Reputation), [spawn rules](Spawning-and-Structures) and [starting levels](Levels-and-Progression).

## Autonomous builders (2.8.0)

The generated loadout file includes `builder` in faction `villagers`. The two built-in shelter profiles select these IDs. There is no special builder boolean: profile `factions` and `loadouts` determine who can found compatible structures or initiate their upgrades. Other autonomous NPCs of the same faction can apply for beds and help with a shared housing project. See [settlements](Settlements) for a mergeable builder loadout and [structure profiles](Creating-Settlement-Structures#profile-reference) for the filters.

---

[Home](Home) · [Configuration map](Configuration-Map) · [Troubleshooting](Troubleshooting-and-Migration)
