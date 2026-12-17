# NPC settlements and autonomous housing

**2.8.0 development build.** This page describes the housing system in [`deb1797` on main](https://github.com/HIKIaqui/TACZ-NPCS-ALIVE/commit/deb1797bba9908fdade1abb042ab989eb2536f88). It is separate from player-assigned follower homes and merchant shops. For the additional village patch, see [Village outbuildings](Village-Outbuildings).

NPCs can establish a shelter, collect materials, build it together, admit residents and extend it when more people need beds. Their projects and resident assignments are saved in the world.

## Try it in a new world

1. Find open, relatively flat ground with oak trees nearby. Keep the area loaded and allow NPC block changes (`/gamerule mobGriefing true` in a test world).
2. The generated `config/tacznpc_loadouts.json` includes a `builder` loadout in the `villagers` faction. If updating an older config, merge this entry rather than deleting the file:

```json
{
  "builder": {
    "skin": {"id": "tacznpcs:entity/villager1.png"},
    "faction": "villagers",
    "relations": {
      "villagers": 50,
      "illagers": -100,
      "monster": -100
    }
  }
}
```

3. Run the following commands as an operator, then let the NPCs work. Summon several builders to test cooperation and upgrades.

```mcfunction
/tacznpcs_reload
/summon tacznpcs:npc ~ ~ ~ {template:"builder"}
/tacznpcs_settlements
```

4. The bundled templates are small demonstration shelters. The first has two beds; the upgrade has four. The default profiles use oak planks for every construction piece, including furniture. More applicants than available beds can trigger the expansion.

| Bundled profile | Template ID | Dimensions (X × Y × Z) | Capacity |
| --- | --- | --- | --- |
| `tacznpcs:abrigo_2` | `tacznpcs:npc/abrigo_2` | 5 × 4 × 5 | 2 |
| `tacznpcs:abrigo_4` | `tacznpcs:npc/abrigo_4` | 10 × 4 × 5 | 4 |

Both profiles select the `villagers` faction and `builder` loadout. See [creating settlement structures](Creating-Settlement-Structures) to replace the examples or supply your own.

## How construction works

- Peaceful, autonomous NPCs can look for an existing same-faction shelter within 24 blocks of its saved origin. They apply for a bed and help with its current project. Followers and merchants do not use the autonomous building goal.
- If no suitable shelter is found, NPCs matching an available base profile can found a new one. The initial search tries nearby cardinal directions; it needs a loaded, dry footprint with solid support and room for the template. It prefers sites where an upgrade can also fit.
- NPCs first use cargo, can convert suitable logs to planks using single-input crafting recipes, pick up nearby required materials, collect dirt for foundations and harvest eligible trees. Tree harvest checks the trunk and connected logs rather than repeatedly cutting just the lowest block. Other arbitrary building materials generally need to be supplied as cargo or dropped items; this is not a general mining or crafting AI.
- Each construction piece costs one unit of its configured material, unless it is already present or is a removal. Paired halves such as beds and doors are one piece. The placed blocks use the actual states from the template.
- NPCs must reach a valid work position. Combat, alerts, conversation, blocked navigation, full cargo, missing supplies or denied block changes can interrupt work. Progress is retained.
- Only completed housing admits residents to its usable, accessible beds. A full shelter with waiting applicants can begin a compatible upgrade. Existing residents keep their bed assignments. A completed room is not a general-purpose repair project or a source of endless automatic upgrades.

## Terrain and upgrades

Upgrades reuse the original template origin without automatic rotation or recentering. They can remove obsolete blocks from the previous layout and build the new pieces. Unrelated solid obstructions, existing block entities, liquids, borders and unloaded chunks can prevent work. A shallow dry depression beneath a new annex can be filled with dirt; a one-block high layer of eligible natural topsoil in the annex can be excavated. Large cliffs, stone or existing buildings still need manual preparation.

Do not build important player structures in the intended expansion area. The original housing system checks fit and overlap, but does not guarantee that land remains free for future stages.

## Sleeping

At night, peaceful NPCs with an assigned settlement bed can navigate to it and sleep. Followers staying at their assigned home and merchants staying in their shop can also find an unoccupied bed there. Beds must exist and be reachable; NPCs wake when day returns or urgent behavior interrupts their rest. Sleeping NPCs cannot start a conversation until they wake. Assigned settlement NPCs are excluded from autonomous [offline travel](Travel). This is separate from [campfire resting](Campfires-and-Resting).

## Inspecting progress and testing supplies

```mcfunction
/tacznpcs_settlements
/tacznpcs_inventory list @e[type=tacznpcs:npc,sort=nearest,limit=1]
/tacznpcs_inventory give @e[type=tacznpcs:npc,sort=nearest,limit=1] minecraft:oak_planks 64
```

The settlement command lists up to 12 closest recorded shelters in the current dimension, with the profile ID, origin, residents, capacity, waiting applicants and project status.

| Status | Meaning |
| --- | --- |
| `N/M pieces` | A construction stage is in progress. The count includes work pieces, not necessarily individual blocks. |
| `complete` | The current stage is complete and no full-house upgrade is pending. |
| `upgrade pending` | Applicants are waiting for a full shelter; an upgrade has not yet begun. |
| `upgrade blocked (...)` | Read the reason and coordinates, check the next profile, terrain, permissions and matching NPCs. |

The coordinate is the template origin, not its center. A profile reload does not rewrite the saved project layout or move existing beds. Back up the world before replacing templates used by an existing settlement.

[Creating settlement structures](Creating-Settlement-Structures) · [Village outbuildings (additional patch)](Village-Outbuildings) · [Commands](Commands)

---

[Home](Home) · [Configuration map](Configuration-Map) · [Troubleshooting](Troubleshooting-and-Migration)
