# Farming and scavenging

**Development build.** These orders are available in builds of `main` that include [farming and scavenging](https://github.com/HIKIaqui/TACZ-NPCS-ALIVE/commit/79b738276465779f76cd8bb8c1e98651e01931c2).

Recruit a [companion](Companions) and assign it a [home](Companions#follower-homes) to unlock **Orders. → Manage Home…**.

## Assign a farm

1. Open **Manage Home… → About Farming → Start farming.** The follower checks its saved farm or looks for the nearest reachable crop plot around its current position.
2. If it cannot find a farm, take it to a planted plot and choose **Take care of this farm.** It records the nearest reachable plot there. For the first test, plant wheat on connected farmland close to the house.
3. Set up storage using one of the options below, then choose **Start farming.** again if the follower reported a missing destination. Choose **Return home.** so the follower starts its home duties.

The follower harvests ripe wheat, beetroot, carrots and potatoes. It **replants the same crop immediately as part of the harvest**. It uses one seed or planting item from the drops, or one from cargo if the plant dropped none. The remaining drops go to storage. Harvesting requires room for those drops and permission to modify the crops.

| Storage | How to set it up |
| --- | --- |
| Automatic | Leave one of each expected drop in reachable chests within 8 blocks of the plot. For wheat, put one wheat in one chest and one wheat seed in another. The follower uses the nearest accessible chests with that item and space for more. Potato plots also expect a destination for poisonous potatoes. |
| A designated chest | Choose **Set a farming chest.**, then sneak and right-click an accessible chest with an empty main hand. All harvest goes to that chest, which can start empty. Choose **Use automatic chest selection.** to clear the designation. |

**Stop farming.** pauses the job. Use **Take care of this farm.** again to change the plot.

## Send a follower for supplies

1. Open **Manage Home… → About Scavenging → Set a loot chest.**, then sneak and right-click an accessible chest with an empty main hand. Use a chest in the same dimension as the follower's home.
2. Choose **Go look for supplies.** The follower looks for a reachable way out and uses the [loot pools](Biome-Loot) for the biome it was standing in when given the order. Its loadout's item interests filter the results.
3. It returns to its home after 24000 game ticks away. When its owner sleeps through the night, the trip becomes due immediately. The home must be loaded and have room for safe arrival.
4. At home the follower walks to the marked chest and unloads the supplies. If it cannot reach the chest or the chest fills up, it keeps any undelivered supplies. Clear space or designate a reachable chest so it can finish.

This order runs independently of the [autonomous quest travel](Travel) toggle.

## Village production (additional 2.8.0 patch)

The [village outbuilding system](Village-Outbuildings) is a separate feature for autonomous settlements. Its farms and orchards generate configurable daily batches into shared warehouse chests without player farming orders. The follower farming/chest rules above do not set village output or storage.

---

[Home](Home) · [Companions](Companions) · [Biome loot](Biome-Loot)
