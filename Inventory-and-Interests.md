# Inventory, interests and item replacement

**File:** `tacznpc_inventory.json`. Profiles use `defaults` and partial `loadouts.<id>` overrides.

| Key | Built-in profile | Bounds / meaning |
| --- | --- | --- |
| canTrade | true | Allow inventory-based trading |
| shareItems | true | Permit online/offline social sharing |
| shareChance | 0.1 | Active social-sharing probability; 0–1 |
| shareCooldownTicks | 1200 | Active sharing cooldown; 20–1728000 |
| maxCargoSlots | 15 | Cargo slots; 1–36, excluding worn equipment |
| pickupRetryTicks | 100 | Failed pickup retry delay; 20–12000 |
| interests | [] in built-in profile | Item priorities/prices; first-install example files may supply lists |
| reputationPricePercent | Tier map | [Trading](Trading-and-Currencies) |

Cargo is separate from equipped items. The 36-slot ceiling is the ordinary player's main inventory plus hotbar, not armor/offhand or modded backpack capacity. Existing excess/legacy cargo is preserved when a limit shrinks; this does not grant unlimited new storage.

## Interest rules

```json
{"defaults":{"interests":[
  {"item":"minecraft:bread","weight":10,"basePrice":4},
  {"tag":"minecraft:logs","weight":5,"basePrice":2},
  {"item":"minecraft:compass","weight":20,"basePrice":15,"protected":true}
]}}
```

| Field | Default | Meaning |
| --- | --- | --- |
| item or tag | Required, exactly one | Item ID or item-tag ID |
| weight | 1 | Utility/interest, finite 0–1000000 |
| basePrice | 1 | Currency value per item, integer 1–1000000000 |
| protected | false | Prevent eviction for more useful loot and exclusion from ordinary shop sales |

Object tags omit `#`. Legacy strings remain valid: `"minecraft:bread"` and `"#minecraft:logs"` mean weight=1, basePrice=1, protected=false.

Exact item rules beat tag rules regardless of order. If several tags match and no exact item matches, the first tag rule wins. Duplicate identical selectors are rejected. A loadout's interests array replaces the whole default array.

Weight and price are independent. Weight 0 is not an attractive pickup; do not use it as a synonym for priceless or protected. Prices select by base item/tag, not NBT or GunId, so one gun-item rule covers several TaCZ models.

## What happens when cargo fills?

Existing matching stacks can merge. Otherwise, the cargo planner compares utility using weight × quantity, respects protected items and only permits a useful replacement under its selection rules. It does not simply delete the first occupied slot.

Ground pickup can accept only part of a stack and leave the rest in the world. Failed items receive a retry delay. Equipped armor/weapons have their own useful-equipment pickup behavior; they are not ordinary shop stock. Offline loot must match an interest and goes to cargo rather than auto-equipping.

Supply requests count both cargo and equipped stock toward their 8/1 target. Equipment exchange through companion orders is an explicit player action and does not require the item's interest.

Inspect with `/tacznpcs_inventory list @e[type=tacznpcs:npc,sort=nearest,limit=1]`.

---

[Home](Home) · [Configuration map](Configuration-Map) · [Troubleshooting](Troubleshooting-and-Migration)
