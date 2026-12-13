# Copilot Instructions for RimWorld Modding Project: Dungeon Pack (Continued)

## Mod Overview and Purpose
The "Dungeon Pack (Continued)" mod enriches RimWorld gameplay by introducing 10 new custom quest locations that come with formidable enemies, bosses, and unique loot. Each dungeon provides a novel experience by diverging from the typical faction bases, offering unique challenges, environments, and powerful rewards. From pirate ship battles to excavating buried cities, these quests are designed for late-game challenges, pushing players to adapt and innovate.

## Key Features and Systems
- **Unique Dungeons**: Each dungeon presents a specific theme and set of challenges, such as pirate ships with cannons or invisible ninja monks.
- **New Items**: Each quest rewards players with unique relics, like an invisibility cloak or a summoning belt.
- **Quest Acquisition**: Quests can be initiated through research and can be restarted using the quest machine.
- **Compatibility**: The mod is compatible with Combat Extended (CE) but might require balancing when combined with other mods.

## Coding Patterns and Conventions
- **C# Classes** are structured to handle different aspects of the mod, such as `DP_QuestRedoerEffect` for quest mechanics.
- Encapsulation is used to keep code modular, with methods such as `Notify_Equipped` and `Notify_Unequipped` in classes like `HediffOnEquip`.
- Implement standard naming conventions: `PascalCase` for public members, `camelCase` for private and local variables.

## XML Integration
- **XML Defs**: Use XML to define game elements like buildings, hediffs (health conditions), and factions.
  - Example XML Def: Define a new building or trap using `<ThingDef Name="YourUniqueName">`
- Ensure XML file paths match expected structure under `E:\SteamLibrary\steamapps\common\RimWorld\Mods\DungeonPack\1.6\Defs\`.

## Harmony Patching
- Utilize the Harmony library for patching core RimWorld methods to introduce new mechanics or alter existing ones.
- Follow the pattern of creating `HarmonyPatch` classes to modify or extend game behaviors without altering original source code.

## Suggestions for Copilot
- **Code Completion**: Use Copilot to predict and complete repetitive code blocks, such as multiple XML entries for new items or dungeons.
- **Error Fixing**: Automate error detection and refactoring suggestions, especially when integrating with other mods or expanding functionality.
- **Pattern Recognition**: Leverage Copilot to recognize common coding patterns within the project, such as patterns in quest generation or item property definitions.
- **Documentation**: Encourage Copilot to generate XML comments for C# methods and classes, enhancing maintainability.

## Additional Resources
- For troubleshooting and community support, use the dedicated Discord channel or the GitHub repository discussion features.
- Utilize tools like RimSort for optimal mod order configuration.

By adhering to this guide, you can effectively develop and expand upon the "Dungeon Pack (Continued)" mod, creating a richly immersive experience within RimWorld.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

