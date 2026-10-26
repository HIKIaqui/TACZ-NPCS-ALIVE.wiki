# Trading, prices and currency denominations

**File:** `tacznpc_inventory.json`. Shops are generated from actual NPC cargo, not a configured infinite offer list.

Sale candidates must be priced by an interest rule, not protected and not configured currency. Worn equipment is excluded. Components, damage, enchantments and TaCZ data remain attached to the sold stack; distinct component variants are not interchangeable stock.

Legacy `genericTrades`, `factionTrades` and `tradeFile` do not configure these generated shops. Editing an ADM static offer file does not replace this stock system. The generated shop sells NPC cargo; it does not provide a general player-to-NPC buyback catalogue.

## Currency list (global)

```json
{"commerce":{"currencies":[
  {"item":"minecraft:emerald","value":1},
  {"item":"minecraft:emerald_block","value":60},
  {"item":"minecraft:netherite_block","value":3600}
]}}
```

These are mod-defined monetary values, independent of crafting recipes. You may add more denominations. IDs must be unique registered non-air items; integer values are 1–1000000000. At least one denomination is required.

Use your copper/silver/gold coins item IDs for a modpack currency. Do not copy a placeholder ID for an item that is not registered.

## Reputation adjustment

Configure `reputationPricePercent` in defaults or a loadout:

| Tier | Default adjustment |
| --- | --- |
| villainized | +100% |
| hostile | +50% |
| hated | +25% |
| neutral | 0% |
| friendly | -5% |
| allied | -10% |
| idolized | -20% |

The keys describe price tiers, not permission to trade with a hostile NPC. Behavioral/reputation gates still apply.

Adjusted unit value = max(1, floor(basePrice × (1 + percentage / 100))). For example, basePrice=20 at friendly -5% gives 19.

Adjustments must be greater than -100 and at most 10000, with at most four decimal places. Partial maps inherit missing tiers.

## Denomination selection

The solver chooses a representable value at or below the quote using at most **three different currency items** and their bounded stack counts. It first maximizes represented value, then minimizes the number of physical coins. It is not just greedy largest-coin-first.

If exact representation is impossible, the value rounds **down**, favoring the player. If there is no positive representation, that offer is omitted. A currency of value 1 usually avoids small unrepresentable prices.

For example, value 100 with the defaults is one emerald block (60) plus 40 emeralds. Monetary values do not follow crafting recipes.

The offer contains exact item counts. A player must provide that displayed combination; the shop does not automatically exchange a gold coin into copper or return change based on monetary equivalence. Quantity changes scale the quoted operation rather than inventing arbitrary payment combinations.

No artificial 8/12-offer cap is imposed, but the existing ADM (The dialogue screen mod used as api) JSON-size limit still exists. Extremely large NBT-heavy stocks can therefore exceed the limit.

Prices are quoted for a conversation and stock is checked again at purchase. Reopen after changing reputation/configuration. The player needs room for the actual result and the NPC needs compatible room for received payment.

---

[Home](Home) · [Configuration map](Configuration-Map) · [Troubleshooting](Troubleshooting-and-Migration)
