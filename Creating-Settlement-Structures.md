# Creating settlement structures

**2.8.0 development build.** This guide configures the autonomous [settlement](Settlements) system on [main at deb1797](https://github.com/HIKIaqui/TACZ-NPCS-ALIVE/commit/deb1797bba9908fdade1abb042ab989eb2536f88). The [additional village patch](Village-Outbuildings) extends this schema with support buildings and daily production.

Every construction stage needs two things:

- A vanilla Minecraft structure template (`.nbt`) defining the exact blocks, block states and relative positions.
- A JSON profile under the server's `config/NpcSchematicsConfig/` defining who can construct the template, what it costs and how it can grow.

This is not the world-generation replacement file `tacznpc_structures.json`, and it does not read WorldEdit `.schem` files directly.

## 1. Export the template

Build a small shelter in a creative test world. Include a floor, walls, roof, entrance and complete beds. Leave room around the beds for NPCs to approach. Use a structure block:

```mcfunction
/give @s minecraft:structure_block
```

Switch it to Save mode. Enter a structure ID such as `my_pack:npc/shelter_1`. Adjust the relative position and size to enclose the entire intended build, including both halves of every bed and door. Disable entity saving, preview the bounding box, and save it.

Include the same original corner in every upgrade. For example, if the first floor occupies relative Y=0, keep this floor and the existing beds at the same relative coordinates in the next export. Add space to the side of the original structure, not by shifting the original structure inside a new bounding box. The mod does not rotate, mirror or align templates automatically.

Vanilla saves the export to:

```text
<world>/generated/my_pack/structures/npc/shelter_1.nbt
```

For a reusable modpack or server configuration, copy the NBT into a datapack as described below.

## 2. Install a datapack

In Minecraft 1.21.1 the resource directory inside a datapack is **`structure` (singular)**. The vanilla world export uses **`structures` (plural)** above. Both lead to the same template ID when loaded through the structure manager.

Example directory tree:

```text
<world>/datapacks/npc_buildings/
├── pack.mcmeta
└── data/
    └── my_pack/
        └── structure/
            └── npc/
                ├── shelter_1.nbt
                └── shelter_2.nbt
```

Use this `pack.mcmeta` for Minecraft 1.21.1:

```json
{
  "pack": {
    "pack_format": 48,
    "description": "Custom NPC construction templates"
  }
}
```

In a mod development project, bundled templates belong in `src/main/resources/data/<namespace>/structure/`. They are loaded by the same mechanism. The built-in examples use the namespace `tacznpcs`.

A template ID is the namespace and relative path without `.nbt`, e.g. `my_pack:npc/shelter_1`. It is not a filename or an absolute Windows path. World-generated templates can take precedence over copies of the same ID in a datapack, so remove or rename an outdated generated copy if testing a newer datapack version.

## 3. Add the JSON profiles

Create `config/NpcSchematicsConfig/shelter_1.json` in the active Minecraft instance or dedicated server. The directory is outside the world datapack. File names are for organization; the `id` inside is how the mod identifies a profile. In the base 2.8.0 build, a missing directory is populated with the two bundled examples. Existing directories are not automatically repopulated when a profile is deleted.

This example assumes the first template has two complete beds. It uses spruce planks to construct most pieces, even where the template contains other materials.

```json
{
  "id": "my_pack:shelter_1",
  "template": "my_pack:npc/shelter_1",
  "type": "shelter",
  "factions": ["villagers"],
  "loadouts": ["builder"],
  "capacity": 2,
  "defaultMaterial": "minecraft:spruce_planks",
  "materialOverrides": {
    "minecraft:red_bed": "minecraft:red_bed",
    "minecraft:stone_bricks": "minecraft:cobblestone"
  },
  "positionOverrides": {
    "1,0,1": "minecraft:oak_planks"
  },
  "upgradesTo": ["my_pack:shelter_2"]
}
```

The position example assumes there is a non-air block at relative X=1, Y=0, Z=1; change or remove it if your template differs. The `materialOverrides` keys refer to blocks actually placed by the template. Remove an override if you want it to fall back to the default material.

The second stage goes in `config/NpcSchematicsConfig/shelter_2.json`. Its NBT must contain at least four complete beds, including the original two at their original positions.

```json
{
  "id": "my_pack:shelter_2",
  "template": "my_pack:npc/shelter_2",
  "type": "shelter",
  "factions": ["villagers"],
  "loadouts": ["builder"],
  "capacity": 4,
  "defaultMaterial": "minecraft:spruce_planks",
  "materialOverrides": {
    "minecraft:red_bed": "minecraft:red_bed",
    "minecraft:stone_bricks": "minecraft:cobblestone"
  },
  "positionOverrides": {
    "1,0,1": "minecraft:oak_planks"
  },
  "upgradesTo": []
}
```

If you leave the bundled profiles enabled as well, the NPC may choose one of them instead. To test only your custom profile chain, move the bundled JSON files out of the active directory, or use different faction/loadout selectors. Do not remove profiles that an existing settlement needs for its next upgrade.

## Profile reference

| Field | Required | Meaning |
| --- | --- | --- |
| `id` | Yes | Unique namespaced profile ID. |
| `template` | Yes | ID of an available vanilla structure template. |
| `type` | Yes | Use `shelter` for housing. Other types have no autonomous construction behavior in the base 2.8.0 build. |
| `factions` | No | List of eligible faction IDs. Missing or empty means any faction. |
| `loadouts` | No | List of eligible loadout IDs. Missing or empty means any loadout. |
| `capacity` | Yes | Maximum residents. Shelters require an integer greater than zero and no greater than the number of complete beds. |
| `defaultMaterial` | Yes | Registered item ID consumed for each ordinary construction piece. |
| `materialOverrides` | No | Map of template block IDs to alternative material item IDs. |
| `positionOverrides` | No | Map of relative `x,y,z` coordinates to material item IDs. Positions must contain real template blocks. |
| `upgradesTo` | No | List of other profile IDs. Missing/empty marks a final stage. |

Both faction and loadout filters must match if both are set. Profiles with a loadout filter are preferred over faction-only or unrestricted profiles; specifying both is most specific. Equal-specificity candidates are shuffled. A profile named in any `upgradesTo` is excluded from initial shelter selection. Joining and working on an existing same-faction shelter does not require every resident to match its original founder's profile.

### Material accounting

The priority is **position override → block override → default material**. One material unit pays for one construction piece. A spruce plank can therefore place a stair, stone wall or bed if the profile allows it. The actual block and its orientation still come from the NBT. Beds and paired two-block blocks use a single material for both halves; the first applicable position override within the piece wins. Avoid conflicting overrides on two halves.

Already-matching pieces and removals do not cost material. Air and structure void do not become construction pieces, and they do not instruct NPCs to clear an entire volume. Template entities and block-entity NBT (e.g. saved chest contents) are not copied. The first palette is used if several are present. Test complex decorative or modded blocks individually.

Only some materials can be obtained automatically. If your profile requires a red bed or cobblestone, supply those items to the NPC to test rather than expecting it to craft beds or mine stone. See [construction supplies](Settlements#how-construction-works).

## 4. Define more upgrade stages

Add one profile and NBT per stage. For example, a three-stage chain can reference `my_pack:shelter_2` from `shelter_1` and `my_pack:shelter_3` from `shelter_2`. Use progressively larger capacities, for example 2, 4 and 7, with enough actual beds.

Validation checks each upgrade link:

- The referenced profile exists and has the same type.
- Housing capacity strictly increases.
- Every **bed head** position from the earlier template remains in the next stage's bed-head coordinate list. Preserve the bed orientation and accessible approach as well for a usable home.
- The full template does not contain mismatched bed/door halves or position overrides on air/void.

The coordinate check is relative to the saved template origin, not the absolute world position. A bed may look like it is in the same part of a larger room while actually having a different relative coordinate. Keep the earlier occupied room in place when expanding. No mandatory 15 × 15 cap exists in the base housing implementation; keeping stages within 15 × 15 prepares them for the additional village patch.

## 5. Load and test

After enabling/changing the datapack or replacing an NBT:

```mcfunction
/reload
```

Wait for the Minecraft resource reload to finish. Then run:

```mcfunction
/tacznpcs_reload
/tacznpcs_settlements
```

If only JSON profiles changed, `/tacznpcs_reload` is sufficient. Vanilla caches structure templates, so running only the mod command after changing an NBT can reuse the previous template. Check the log for `Loaded ... NPC building profiles` or the first validation failure. Invalid input rejects the whole profile set and keeps the previous valid settings.

For a clean test, summon compatible builders on an open plot with the relevant resources available. Add enough NPCs to fill the first shelter and create waiting applicants. Use the settlement command to inspect construction and the upgrade. Existing recorded plans are saved snapshots; testing a changed template on an already-started or completed building does not prove the new NBT was ignored.

## Common errors

| Error | What to check |
| --- | --- |
| `references missing template` | Namespace/path, singular directory in the datapack, correct world, enabled pack and resource reload. |
| `Duplicate schematic ID` | Two active JSON files share an internal ID, even if filenames differ. |
| `references missing upgrade` | Link the target's profile ID, not the NBT template ID. |
| `Capacity ... exceeds ... beds` | Count full beds, not individual halves. |
| `Missing other half of block` | Export the complete pair and matching orientation/properties. |
| `must keep the previous beds in place` | Compare bed-head relative coordinates across the complete upgrade chain. After fixing a template, run `/reload`, wait, then `/tacznpcs_reload`; also check for old generated copies of the same ID. |
| `Unknown setting` | Check the schema and build version. The extra village fields require their separate patch. |

---

[Home](Home) · [Settlements](Settlements) · [Village outbuildings](Village-Outbuildings) · [Troubleshooting](Troubleshooting-and-Migration)
