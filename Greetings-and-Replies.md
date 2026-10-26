# Greetings and contextual replies

## Reputation greetings

**File:** `tacznpc_greetings.json`.

```json
{
  "enabled":true,
  "defaults": {
    "neutral":[],
    "friendly":["Good to see you."],
    "allied":["What do you need, friend?"]
  },
  "factions": {
    "settlers": {
      "friendly":["Welcome back to the outpost."]
    }
  },
  "loadouts": {
    "guard": {
      "allied":["I've got your back."]
    }
  }
}
```

Keys are `villainized`, `hostile`, `hated`, `neutral`, `friendly`, `allied`, `idolized`. See [tier boundaries](Factions-and-Reputation).

For the current tier, priority is loadout → faction → defaults → authored opening text. A string or array of alternatives is accepted. Empty arrays fall through rather than silencing the greeting. Each tier allows at most 128 nonblank lines of at most 2048 characters.

`enabled=false` preserves authored greetings. A line is selected once when opening a conversation and stays stable for that session. Hostile greetings do not grant permission to talk to a hostile NPC.

## Activity and news

**File:** `tacznpc_dialogue_replies.json`.

```json
{
  "defaults": {
    "activity":[],
    "news":["Nothing new today."],
    "help":[],
    "follow":[]
  },
  "loadouts": {
    "guard": {
      "activity":["Watching the road."]
    }
  }
}
```

Each topic accepts a string or up to 128 nonblank alternatives, each at most 2048 characters. Missing/empty topics inherit rather than suppressing a fallback.

For `What are you doing here?` / `Any news around here?`, priority is:

1. Active quest's dialogue for this loadout.
2. Active quest's default dialogue.
3. Replies file: loadout, then defaults.
4. Compatible authored generic reply, then built-in fallback.

The activity and news topics resolve independently. Defining quest activity alone does not remove fallback news.

`help` and `follow` remain recognized fallback fields. Functional supply requests and recruitment/orders now have their own generated behavior; these strings are not switches for request eligibility or companion ownership. Configure [Requests](Requests), [Reputation](Factions-and-Reputation) and [Companions](Companions) for those features.

All dialogue inputs, including requests and greetings, are installed as one dialogue reload group. A rejected input can keep all of that group's previous settings active. Successful reload closes existing conversations.

---

[Home](Home) · [Configuration map](Configuration-Map) · [Troubleshooting](Troubleshooting-and-Migration)
