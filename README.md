# Minecraft Datapack Builder

An AI-agent skill that builds Minecraft Java Edition data packs that actually load, from your idea to a ready-to-install pack folder: correct pack structure, `pack.mcmeta` and current pack format numbers, load and tick functions, scoreboards and selectors used safely, a testable loot table, advancement, and predicate, plus a complete example pack and a Python validator that checks JSON and layout before you launch the game.

Java Edition only. Bedrock uses behavior packs with a different format. Independent skill, not affiliated with Mojang or Microsoft.

Get the skill on Agensi: https://agensi.io/skills/minecraft-datapack-builder

## What it builds

- First pack from zero, avoiding the nested-folder and plural-folder traps
- Functions, `#minecraft:load` and `#minecraft:tick`, and their limits
- Scoreboard objectives, fake players, and narrowed selectors
- Loot tables, advancements with rewards, and predicates
- Testing on a copied world, reading the log, updating across versions
- Troubleshooting a pack that does not load or does nothing

Works with any Agensi-connected agent. Python 3 runs the validator script; without it, the agent applies the same checks by hand.
