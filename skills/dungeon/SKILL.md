---
name: dungeon
description: "Prepare for a dungeon in World of Warcraft: Forever: whether the character is ready for a dungeon, what to bring, and the quests to take in. Use when the player asks for this about their character."
---

## Steps
1. The dungeon's reference: from `get_next_steps` `suggestions` (kind `dungeon`, each with why), or `find` with its name.
2. `get_details` with that reference: group-finder levels, entrance, nearest flight master, each boss's loot (stats, drop chance, `usableFrom`, and `upgrade` when it beats what the character wears) and its quests with the character's status.
3. Gear: loot with `upgrade` is worth hoping for. For upgrades from other sources before going in, `get_gear_plan` with levels ahead up to the dungeon's range.
4. Quests, as the game's dungeon journal lists them: one entry per quest line, named for its last step in the dungeon, with `minLevel` where the line starts. A line with `steps` is a chain; `next` is the step to do now, which may come before the dungeon (pick it up and do it first) or be in it. Its `status` says where the line stands: `available` to pick up (from `at` when known), `in_progress` when a step is in the quest log, `needs_quest` or `needs_level` with what stands in the way. `get_details` on a step's reference gives its giver and place. A quest without `at` may start inside the dungeon (from an NPC or an item there) or have a giver whose place Questmate lacks: say which from `get_details` or the web, not from the missing place. `breadcrumbs` are listed apart: optional quests that only lead to one of the dungeon's; skip those marked `noLongerNeeded`.
5. `show_map` for the dungeon's zone with its reference and the quests to pick up in `refs`, and the `flights` layer.

6. Supplies: `find` with `need` "ammo" (for hunters) or "class_reagents", and "pet_food" with the pet's family, for the nearest vendors.

## A good answer
- Ready or not, against the group-finder range.
- The loot worth hoping for, by slot, compared with what the character wears, with drop chances and when it becomes usable.
- Quests to take in, in the order to get them, the ones picked up inside, and the route to the entrance.
- Supplies for the class (food, drink, bandages, ammunition, pet food) and repairs.
- Boss tactics, if wanted, with their source: the dungeon's ForeverDB `url` or the web.

The player's own words come first: when they ask for something different from these steps, do what they ask. Questmate is one source: for anything it lacks, search the web as you would without it.
