# Factions, relations and player reputation

## NPC-to-NPC and NPC-to-mob relations

Loadout `faction` defines identity. `relations` is a numeric object, replacing the removed `aligned` and `opposed` arrays:

```json
{
    "faction":"settlers",
    "relations": {
        "settlers":50,
        "trader":100,
        "raiders":-100,
        "monster":-100
    }
}
```

This is a loadout object, not a complete root file. Relations are directional: A liking B does not mean B likes A. Social actions that require mutual alliance check both directions. Sharing a faction or entity type does not automatically create an alliance; explicitly configure it.

For another TACZ NPC, an exact target loadout ID wins over its faction ID. Explicit 0 overrides a broad hostile/ally faction value. If neither exists, the value is 0.

`tacznpc_factions.json` groups non-NPC entity types:

```json
{
    "settlers": ["minecraft:villager","minecraft:wandering_trader"],
    "raiders":["minecraft:pillager","minecraft:vindicator"]
}
```

Configured entity groups take precedence over vanilla mob categories such as `monster`. If several configured groups match, the lowest configured relation wins. Player relationships do not use `relations.players`; that field is rejected.

## Player reputation

**File:** `tacznpc_reputation.json`.

```json
{
    "hostileAt":-50,
    "alliedAt":50,
    "tradeMinimum":-49,
    "defaultFactionReputation":0,
    "factionDefaults": {
        "settlers":10
    }
}
```

**Effective reputation = player–faction reputation + player–individual-NPC reputation.** It is used for reputation checks. Personal reputation is keyed by the NPC's UUID, so friendship with one NPC need not make its faction friendly.

| Field | Built-in | Validation |
| --- | --- | --- |
| hostileAt | -50 | Must be negative |
| alliedAt | 50 | Must be positive |
| tradeMinimum | -49 | Must exceed hostileAt |
| defaultFactionReputation | 0 | Initial value for unspecified factions |
| factionDefaults | {} | Initial score by faction |

Stored scores support -1,000,000,000 to +1,000,000,000 per component, not merely -100 to 100. New faction defaults apply where no explicit score is stored; they do not overwrite saved scores.

## Display/price/greeting tiers

| Tier | Effective score |
| --- | --- |
| villainized | ≤ -100 |
| hostile | -99 to -50 |
| hated | -49 to -25 |
| neutral | -24 to 24 |
| friendly | 25 to 49 |
| allied | 50 to 99 |
| idolized | ≥ 100 |

These tier boundaries are fixed. Changing hostileAt/alliedAt changes behavioral gates, not the fixed greeting/price tier names.

Player hits cause −5 personal reputation. The NPC uses the **pre-hit effective reputation** when deciding whether to tolerate a hit. For example, the first hit at 50 starts from allied and leaves you at 45. A qualifying light hit can also trigger [brief retaliation](Behavior-and-Perception#combatawareness).

## Faction exposure and witnesses

When a player's kill of an NPC is witnessed, or the faction has already identified the player, the kill costs 5 faction reputation. An unseen kill can be counted later if that faction identifies the player during the retention window.

The `exposure` section of `tacznpc_reputation.json` controls both windows. `durationTicks` and `unseenKillRetentionTicks` each default to 24000. With `resetOnSleep: true`, completing a night of sleep clears the current exposure and pending unseen kills.

Development builds give [merchants](Merchants) their own configurable kill penalty.

Use [reputation commands](Commands) for inspection and administration. Use [greetings](Greetings-and-Replies) and [prices](Trading-and-Currencies) to customize reactions.

---

[Home](Home) · [Configuration map](Configuration-Map) · [Troubleshooting](Troubleshooting-and-Migration)
