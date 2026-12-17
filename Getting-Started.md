# Getting started

## Install and configure

Install the [TACZ NPCs Alive release](https://github.com/HIKIaqui/TACZ-NPCS-ALIVE/releases/tag/ConfigAndOptimizationUpdate) with NeoForge for your Minecraft version. The examples below use Minecraft 1.21.1 and Java 21. The 2.7.1 build requires TaCZ 1.2.0 or newer and ADM 0.8.5. Use matching builds on the client and dedicated server.

From the main menu, open **Mods**, select **TacZ: NPCs**, then click **Config** to edit the local instance. See [Configuration menu](Configuration-Menu) for scopes, tooltips and reset. Dedicated servers use their own `config/` directory. See the [configuration map](Configuration-Map) for loadouts and other JSON files.

## First custom NPC

Merge this entry into `config/tacznpc_loadouts.json`:

```json
{
  "guard": {
    "faction": "settlers",
    "relations": {
      "settlers": 50,
      "monster": -100
      },
    "names": ["Morgan", "Robin"],
    "primary": "%tacz:ak47",
    "helmet": "minecraft:iron_helmet"
  }
}
```

The complete object above is a minimal standalone file. On an existing installation, add its `guard` property alongside the other loadouts instead of replacing them.

Run:

```mcfunction
/tacznpcs_reload
/summon tacznpcs:npc ~ ~ ~ {template:"guard"}
/tacznpcs_quest status @e[type=tacznpcs:npc,sort=nearest,limit=1]
```

The AK-47 GunId must exist in the installed gunpack. The summon command is an administrator test; creating a loadout does not itself add a natural spawn rule.

## Make it useful

- Give `guard` some [interests](Inventory-and-Interests), so it collects and sells supplies.
- Use [structure replacement](Spawning-and-Structures) to introduce the loadout into world generation.
- Use [reputation](Factions-and-Reputation) to set the player's relationship.
- Give the NPC cargo with [inventory commands](Commands) to test its shop.
- Set faction reputation to 50 to test recruitment; the standard initial reputation is 0.

## Test autonomous construction (2.8.0 development build)

Use the built-in builder loadout and a clear area with nearby wood to test [autonomous settlements](Settlements). Use [creating settlement structures](Creating-Settlement-Structures) to export and register custom vanilla NBT templates, define materials and create upgrade stages. These features require the newer 2.8.0 build, not the published 2.7.1 release linked above.

## Editing rules

Use JSON with double quotes, no comments and no trailing commas. IDs and field names are case-sensitive. Use fully qualified registry IDs such as `minecraft:bread`.

Most time values use ticks: 20 ticks is one second at 20 TPS. Distances use blocks. A probability of 0.25 means 25%; a selection weight of 25 is a relative weight, not 25%.

The included examples form a small complete demonstration using `guard`. They are not a replacement for an existing modpack's configuration. Merge the fields you need, reload, then inspect both the command response and server log.

---

[Home](Home) · [Configuration map](Configuration-Map) · [Troubleshooting](Troubleshooting-and-Migration)
