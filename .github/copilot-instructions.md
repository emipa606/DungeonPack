# GitHub Copilot Instructions for Dungeon Pack (Continued)

## Mod Overview and Purpose

**Dungeon Pack (Continued)** is an update of the original **swablus** mod. It enhances the RimWorld game by introducing ten new custom quest locations filled with powerful enemies, bosses, and unique loot. These dungeon quests offer diverse challenges, settings, and rewards, suitable for late-game play.

## Key Features and Systems

### New Dungeons
- **Pirate Ship Battle**: Engage in combat on a pirate ship with cannons.
- **Mountain Excavation**: Dig into the mountain to uncover a lost, buried city.
- **Invisible Ninja Monks**: Battle against ninja monks who are invisible.
- **Maze Navigation**: Navigate a maze filled with traps and madmen.

Each dungeon offers a unique challenge and a powerful custom reward.

### New Items
- **Reusable Mechanoid Ally Summoner**: Summons a mechanoid ally repeatedly.
- **Invisibility Cloak**: Makes the wearer invisible.
- **Phasing Belt**: Grants the wearer phasing abilities.
- **Zeus Hammer**: Strikes a lightning bolt upon hitting.

### Obtaining the Quest
Quests can be initiated by research and restarted using a quest machine.

## Coding Patterns and Conventions

### Directory Structure
- **Source**: Contains C# source files.
- **1.6\Defs**: Contains XML definition files.

### C# Files
- **DP_QuestRedoerEffect.cs**: Handles effects for quest redoing.
- **LostMercyEffect.cs**: Manages effects related to lost mercy.
- **HediffOnEquip.cs**: Manages hediffs associated with equipment.
- **DungeonPackMod.cs**: Main mod class.
- **HediffOnEquipComp.cs**: Component for hediffs on equipment.

### XML Files
- **Buildings.xml**: Defines building-related data.
- **Trigger.xml**: Defines trigger-related data.
- **Hediffs.xml**: Defines hediff-related data.
- **Factions.xml**: Defines faction-related data.
- **DP_MapGrandWalls.xml**: Defines custom map data.

## XML Integration

**Dungeon Pack (Continued)** uses XML files to define various game elements such as buildings, triggers, hediffs, factions, and custom map data. XML files are located in the `1.6\Defs` directory. Each XML file defines specific game elements, ensuring mod compatibility and functionality.

## Harmony Patching

Harmony patching is used to modify vanilla RimWorld behavior to integrate new features. Key Harmony patches include:
- Modifying quest initiation and redoing mechanisms.
- Enhancing enemy behavior and combat dynamics.
- Implementing unique item effects and interactions.

## Suggestions for Copilot

### General Guidelines
- **Follow C# Best Practices**: Use meaningful variable names, adhere to coding standards, and maintain readability.
- **Respect XML Structure**: Ensure XML modifications align with RimWorld's expected format and avoid breaking vanilla functionality.
- **Test Thoroughly**: After implementing changes, thoroughly test the mod to ensure stability and compatibility.

### Specific Suggestions
- **Quest Management**: Focus on improving quest initiation, redoing, and progression.
- **Enemy Behavior**: Enhance enemy AI to make battles more engaging.
- **Item Effects**: Develop unique and innovative effects for new items.
- **Harmony Patches**: Ensure patches are well-documented and maintain compatibility with other mods.

## Additional Resources

- **Custom Quest Framework**: Used for quest management.
- **Vanilla Expanded**: Provides additional factional content.
- **Geological Landforms**: Enhances map generation.

## Support

For any issues or questions, please:
- Use the Discord channel for error reporting.
- Post logs using the Log Uploader.
- Sort mods using RimSort for better compatibility.

By following these guidelines, you can contribute effectively to the **Dungeon Pack (Continued)** mod and enhance the RimWorld experience for players.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

