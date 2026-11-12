# Resting, campfires and social space

**File:** `tacznpc_behavior.json`. `rest` and `campfire` support partial loadout overrides. `campfires` is world policy and has no per-loadout override.

## rest: active rest at points of interest

| Key | Default | Meaning / bounds |
| --- | --- | --- |
| enabled | true | Allow active rest |
| poiTypes | ["minecraft:meeting"] | POI registry IDs, not block IDs |
| searchRadius | 24 | POI search radius; 1–64 |
| searchIntervalTicks | 100 | Search cadence; 20–72000 |
| chance | 0.5 | Attempt probability; 0–1 |
| minDurationTicks | 200 | Minimum resting duration; at least 1 |
| maxDurationTicks | 600 | Maximum duration; ≥ minimum, ≤72000 |
| minCooldownTicks | 600 | Minimum cooldown; at least 20 |
| maxCooldownTicks | 1800 | Maximum cooldown; ≥ minimum, ≤72000 |
| travelTimeoutTicks | 200 | Time allowed to reach the rest location; 20–72000 |
| speed | 1 | Navigation multiplier; >0–4 |
| socialRadius | 6 | Social vicinity; 0–24 |

Rest is subordinate to urgent behavior. It does not make an NPC ignore combat. The separate offline `rest` action spends [time-wallet](https://github.com/HIKIaqui/TACZ-NPCS-ALIVE/wiki/Offline-Actions) credit to heal; its cost is not configured here.

## campfire: NPC capability

| Key | Default | Meaning / bounds |
| --- | --- | --- |
| useAsRestPoi | true | Use campfires for resting |
| canCreate | true | Permit building; also required by offline placeCampfire |
| canLight | true | Permit ignition |
| creationCooldownTicks | 2400 | Construction cooldown; 20–1728000 |
| buildDurationTicks | 60 | Build duration; 1–1200 |
| igniteDurationTicks | 40 | Ignition duration; 1–1200 |
| requireSky | true | Require sky exposure for creation |

## campfires: global world settings

| Key (case-sensitive) | Default | Meaning / bounds |
| --- | --- | --- |
| CampfiresExtinguishAfterTime | true | Enable timed extinction |
| CampfiresTimeToExtinguish | 6000 | Lifetime in ticks; 20–1728000 |
| maxResters | 4 | Occupancy cap; 1–12 |
| minSpacing | 12 | Placement spacing; 4–64 |

```json
{
  "campfires": {
    "CampfiresExtinguishAfterTime":false
  },
  "loadouts": {
    "guard": {
      "campfire": {
        "canCreate":false,
        "canLight":true
      }
    }
  }
}
```

The example disables timed extinction globally and prevents the guard from creating campfires. It still permits lighting existing ones. Disabling construction does not disable the other offline actions.

---

[Home](Home) · [Configuration map](Configuration-Map) · [Troubleshooting](Troubleshooting-and-Migration)
