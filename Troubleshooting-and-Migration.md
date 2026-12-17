# Troubleshooting and migration

## Reload said something succeeded, but nothing changed

1. Edit the active server's config directory.
2. Run /tacznpcs_reload and read every response.
3. Open the server log; find the first rejected file/field.
4. Reopen conversations/shops after policy changes.
5. Use a fresh NPC for starting equipment/minimum spawn level tests.

Reload groups are independent. A rejected file retains its group's old snapshot, which can look like an ignored edit.

## Common symptoms

| Symptom | Check |
| --- | --- |
| NPC attacks its own faction | Relations are directed; same faction is not implicit alliance. Configure both sides where needed. |
| Hostile dialogue text never appears | Hostility can prevent opening a conversation; text does not bypass server gates. |
| Cannot recruit | Effective reputation must meet alliedAt; verify personal plus faction score and existing ownership. |
| Cannot talk after a fight | Ordinary NPCs can remain alert. The owner interaction exception applies only to their own follower. |
| Follower stands still | Waiting mode, leader offline/dead/other dimension, unloaded chunks, conversation, or a blocked navigation path. No recovery teleport exists. |
| Follower refuses a home | Stand the follower under a roof with mostly closed walls and check the connected clear floor area. See [follower homes](Companions#follower-homes). |
| Config screen asks you to leave the world | Open it through **Mods → Config** from the Minecraft main menu. See [configuration menu](Configuration-Menu). |
| Wrong equipment is offered | A nonempty offhand takes precedence. Empty it to use the main hand. |
| NPC holds fire | An ally can block the shot corridor; inspect shotCheck before increasing burst size. |
| NPC firing crashes with `Unexpected value: dmr` | Use a build with the [DMR compatibility fix](Combat#dmr-in-development-builds). |
| Friendly-fire damage still high | Confirm source is this mod's NPC, rules enabled, ally/group recognition and shooter loadout. Player shots are unchanged. |
| Shop empty | Cargo rather than equipment; priced interest; not protected/currency; canTrade; reputation; representable positive price. |
| Equivalent coins refused | Payment is the exact displayed item combination, not an automatic currency exchange. |
| Request unavailable | Mean-positive interests, 8/1 stock target including equipment, capacity, cooldown and reputation. |
| Quest assignment fails | Allowed loadout/dimension, acceptance exclusions, outside-objective and travel-distance rules. |
| Travel never starts | Global travel defaults false; active quest, credit and observation/safety gates also apply. Companions do not travel. |
| No offline loot | Valid biome pool, enabled affordable action, interest match, cargo room; no pools means no eligible loot action. |
| NPC has no new gear after reload | Existing equipment persists; identity reload does not reroll it. |
| Military starts at level 2 | Built-in floor for the exact military loadout ID; set minSpawnLevel=0 to remove it. |

## Autonomous construction (2.8.0)

| Symptom | Check |
| --- | --- |
| Builder never starts work | Compatible loadout/faction profile, peaceful autonomous NPC, mobGriefing, valid loaded plot and supplies. An older loadout file may need the builder entry merged in. |
| House complete but not upgraded | The house needs a full resident list and waiting applicants, plus a compatible configured upgrade. Run /tacznpcs_settlements; inspect its blocker or supply/navigation issues. |
| Upgrade blocked by terrain | Clear the indicated obstruction or prepare a dry, solid annex. Only shallow earthwork is automatic. |
| Fixed NBT but still get `must keep the previous beds in place` | Compare relative bed-head positions, then /reload, wait for completion, then /tacznpcs_reload. Check for a generated template masking your datapack. |
| Changed template but old project remains | Layouts already recorded by the settlement are saved snapshots. Test on a fresh settlement; do not delete world data to force it. |
| Unknown setting minResidents or dailyProduction | These fields require the [additional village patch](Village-Outbuildings), not just base 2.8.0. |
| Village production not appearing | On the additional patch: check admitted residents, completed farm/warehouse, day change, loaded valid chests and pending deliveries. |

See [creating settlement structures](Creating-Settlement-Structures#common-errors) for template validation and file paths.

## Removed or misleading old configuration

- Replace aligned/opposed with faction plus numeric relations. The old arrays are rejected.
- Use factionDefaults for players; relations.players is rejected.
- Stock-based currency shops replaced genericTrades/factionTrades/tradeFile for these NPCs. Legacy static ADM shops do not configure their generated stock.
- Offline loot is selected by biomes. Old loot files containing loadout selectors must be moved outside the active directory and migrated; every active JSON is validated.
- loot.table in offline action profiles is ignored.
- Use English reputation tier keys. Legacy aliases remain accepted only for migration; duplicate aliases/canonical keys for the same tier are rejected.
- Arrays are not all merged: interests replace, greetings/replies fall back, biome pools replace.

## State is not configuration

NPC cargo, ownership, XP, active requests and reputation are saved state. Deleting a config is not a safe way to reset all NPC state. Travel's ledger can contain the current serialized copy of an absent NPC.

Inspect with commands first. Keep normal world backups when migrating an established population, especially travel. This wiki's examples are inputs, not saved-world recovery tools.

## Limits to remember

Cargo max is 36 ordinary slots. Follow distances and support duration are fixed code choices. Shotgun/native gun spread can still produce accidental hits after the pre-shot check. The full modpack i made this mod for and very large populations can have additional compatibility/performance effects; successful small server tests do not prove every combination.

---

[Home](Home) · [Configuration map](Configuration-Map) · [Troubleshooting](Troubleshooting-and-Migration)
