# Merchants

**Development build.** This page covers merchant profiles and dialogue as of [`e7b94f3`](https://github.com/HIKIaqui/TACZ-NPCS-ALIVE/commit/e7b94f37221ef5123a9bcfd8e4c5a5e2fa85f0f7) on `main`.

Merchants focus on selling. They gain XP when they sell to a player or to another eligible NPC. A merchant can follow a player who offers to show it a shop, then stay there if the room meets its profile's requirements.

## Spawn the default armorer

The generated `config/tacznpc_merchants.json` contains an `armorer` profile. A fresh loadout file includes a `merchant` loadout that references it. In an existing `config/tacznpc_loadouts.json`, add `"merchantProfile": "armorer"` to the loadout you want to use and keep its equipment, skin, faction and relations. Here is a minimal test loadout.

```json
{
  "merchant": {
    "merchantProfile": "armorer",
    "equipment": { "table": "tacznpcs:npc/villager" },
    "faction": "villagers",
    "relations": { "villagers": 50, "illagers": -100, "monster": -100 }
  }
}
```

Merge the `merchant` entry into the existing file, then run the following as an operator.

```mcfunction
/tacznpcs_reload
/summon tacznpcs:npc ~ ~ ~ {template:"merchant"}
```

Naming a loadout `merchant` is optional. The profile reference determines its behavior.

## Show the merchant a shop

1. Open **About your shop… → What does the shop need?** The merchant lists its requirements and shows translated display names for specific blocks.
2. Choose **Follow me. I know a place for your shop.** Take the merchant inside the room. By default it runs from danger during the escort.
3. Choose **Set up your shop here.** The default armorer needs a covered room with 25 clear floor blocks under at least three blocks of headroom, block light of at least 8 across the floor, a bed, one Smithing Table and two Barrels. The minimum floor area comes from the [follower homes config](Companions#follower-homes). If it refuses, its reply identifies the failed check.

## Customize a profile

Add a new root key to `tacznpc_merchants.json`, then reference that ID from any loadout. The profile fields are as follows.

| Field | Effect |
| --- | --- |
| `xpPerCurrencyUnit` | XP per unit of actual sale value. At the default 0.1, a sale worth 10 units awards 1 XP. Fractional XP carries over. |
| `killReputationPenalty` | Faction reputation lost when the player kills this merchant. The default is 50, including unseen kills. |
| `fleeDuringEscort` | Whether the merchant withdraws when there is danger while escorting. Defaults to true. |
| `house` | `minInteriorHeight`, `minBlockLight`, `requiresBed` and up to four `requiredBlocks` entries. Each entry uses `block` and `count`. A selector can be a block ID or a `#` block tag. |
| `restock` | `scavengingRollsByLevel` starts at level 0 and repeats the last value at higher levels. `defaultTargetStock` and `targetStockByItem` set the stock totals that restocking aims to reach. |
| `prices` | `byItem` overrides base prices. `defaultPrice` covers goods without an item override or an existing loadout price. |
| `dialogue` | Text for the shop menu, escort, house requirements and success or failure replies. |

Every in-game day, a loaded merchant restocks at its next scheduled check. It draws from the [regional loot pools](Biome-Loot) at its shop, or at its current position before it settles. The armorer starts with two rolls at level 0 and goes up to five. Its target is four of most eligible items and one iron sword. Actual stock depends on loot results and cargo space. A nearby NPC buyer needs a good enough relation with the merchant, interest in the goods, compatible currency and room for the purchase. Player sales follow the [trade and currency rules](Trading-and-Currencies).

### Change the shop dialogue

Set these fields under the profile's `dialogue` object. Omitted keys keep their built-in text.

```json
{
  "aboutShop": "About the armory…",
  "lookingForShop": "I'm looking for a place to set up the armory.",
  "requirementsOption": "What should I put inside?",
  "roomRequirements": "I need at least {floorSpace} clear floor blocks and {height} blocks of headroom.",
  "missingBlock": "Bring me {count} × {block} for the armory."
}
```

`aboutShop` changes the **About your shop…** button. `lookingForShop`, `showingShop` and `hasShop` change what the merchant says at different stages. The requirements list still enumerates the bed and configured blocks. Room text can use `{height}`, `{light}` and `{floorSpace}`. Missing-block replies can use `{count}` and `{block}`.

---

[Home](Home) · [Loadouts and equipment](Loadouts-and-Equipment) · [Trading and currencies](Trading-and-Currencies)
