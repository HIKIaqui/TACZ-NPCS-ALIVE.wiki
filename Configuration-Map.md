# Configuration map and inheritance

All paths below are relative to the active server's `config/`. The [configuration menu](Configuration-Menu) edits supported settings in the local instance.

| File or directory | Controls | Override shape |
| --- | --- | --- |
| tacznpc_loadouts.json | Names, equipment, skins, faction identity and directed relations | Root keys are loadout IDs |
| tacznpc_factions.json | Groups of vanilla/modded entity types | Root keys are group IDs |
| tacznpc_structures.json | Structure mob replacement rules | Root keys are structure IDs |
| tacznpc_behavior.json | Rest, perception, escape, campfires, combat, gun modifiers, friendly fire | Global sections → loadouts.ID.section; campfires is global only |
| tacznpc_inventory.json | Cargo, interests, sharing, shop policy and currencies | defaults → loadouts.ID; commerce is global |
| tacznpc_reputation.json | Hostile/allied thresholds and initial faction scores | Global; factionDefaults by faction ID |
| tacznpc_follower_homes.json | Minimum and maximum clear floor area for assigning a home | Global only |
| tacznpc_requests.json | Supply request eligibility and rewards | defaults → loadouts.ID |
| tacznpc_dialogue.json | Conversation limits and profile selection | Ordered rules |
| tacznpc_dialogues/*.json | Authored conversation graphs | Profiles selected by rules |
| tacznpc_dialogue_replies.json | Activity/news fallback lines | defaults → loadouts.ID |
| tacznpc_greetings.json | Reputation-based opening lines | loadout → faction → defaults → authored greeting |
| tacznpc_quests.json | Autonomous quest checks, progression and minimum spawn levels | Global progression; loadouts.ID.minSpawnLevel |
| tacznpc_quests/*.json | Autonomous quest definitions and quest dialogue | Per definition; optional loadout dialogue overrides |
| tacznpc_offline_actions.json | Time wallet, action costs and selection weights | offlineActions → loadouts.ID.offlineActions |
| tacznpc_loot/*.json | Offline loot pools selected by biome | Exact biome file replaces default.json |
| tacznpc_travel.json | Experimental offline relocation | Global only |
| tacznpc_travel_biomes.json | Horizontal travel distances for biome objectives | Defaults, biome IDs and biome tags |
| [NpcSchematicsConfig/*.json](Creating-Settlement-Structures) (2.8.0) | Autonomous housing profiles, template IDs, material costs and upgrade links | One profile per file; faction and loadout filters |

Development builds also use [`tacznpc_merchants.json`](Merchants), whose root keys are merchant profile IDs referenced by a loadout's `merchantProfile`.

The actual construction layout is a vanilla NBT resource in a datapack, not a JSON in this directory. The [additional village patch](Village-Outbuildings) adds support-building types, resident thresholds and daily item production to these profiles.

## One ID connects several files

`guard` in loadouts, inventory, behavior, requests and progression refers to the same loadout ID. A faction such as `settlers` is a separate identity that several loadouts may share. A TaCZ GunId such as `tacz:minigun` is different again from its shared item ID `tacz:modern_kinetic_gun`.

## Inheritance is not universal

- Behavior sections inherit missing fields. Combat resolves common ranges and category overrides before weapon-ID percentages.
- Inventory and request profiles inherit missing fields from `defaults`.
- A loadout's `interests` array replaces the default array. It does not append.
- Reputation price entries and weapon modifier entries inherit missing fields.
- Empty greeting/reply arrays mean fallback, not silence.
- A biome file replaces the fallback pools. `"pools": []` intentionally supplies no loot.
- Identity loadouts do not inherit another named loadout.

## Reload boundaries

Use `/tacznpcs_reload`. Each subsystem has its own result; this command is not one transaction across every file.

Templates/factions/structures are parsed together. Offline actions and biome loot are loaded together. Dialogue profiles, replies, greetings and request settings are installed together. A failed subsystem reload retains its previous snapshot; other subsystems may still reload successfully. Read the log.

Settlement profiles are installed together. A rejected profile retains the previous set. For changed NBT files, run `/reload` first, wait for it to complete, then `/tacznpcs_reload`. Saved construction plans and bed assignments are world state.

Missing new fields usually inherit current built-ins, so an older file can gain new defaults without being rewritten. The current built-in gun-specific modifier map is empty. Older files retain any explicit entries they already contain. See [migration](Troubleshooting-and-Migration) for obsolete schemas.

Files under `tacznpc_examples/biome-loot-v0.2/` are references, not active configuration. Runtime-generated ADM conversation/shop definitions are implementation data; edit this mod's inputs rather than generated offers.

---

[Home](Home) · [Configuration map](Configuration-Map) · [Troubleshooting](Troubleshooting-and-Migration)
