# GitHub Copilot Instructions for Just Better Pawn Generation (Continued)

## Mod Overview and Purpose

**Just Better Pawn Generation (Continued)** is an updated version of The13thRonins' mod compilation that completely overhauls the pawn generation system in RimWorld. The mod aims to reduce the generation of useless and god-like pawns by ensuring that all pawns are more useful and balanced. It achieves this by implementing several changes, including:

- Removing random skills and deriving all skill points from backstories.
- Introducing custom backstories with balanced points and equal distribution of skills.
- Overhauling traits to remove unbalanced or negative traits and alter some traits for better balance.

## Key Features and Systems

### Minimum Age Mod
- Pawns can no longer spawn without an adult backstory, raising the minimum age of generated pawns to 20.

### No More Random Skills
- Removes all random skills, ensuring that skill points are derived solely from backstories.

### Editable Backstories
- Provides 6 child and 78 adult backstories that are balanced, with each skill having an equal share of the total possible points.

### Overhauled Traits
- Removes or alters certain traits to improve balance, such as removing negative traits and adjusting traits like Brawler and Pyromaniac.

## Coding Patterns and Conventions

### C# Coding Patterns
- **Naming Conventions**: Use PascalCase for class names and camelCase for method and variable names.
- **Documentation**: Include XML documentation for classes and methods to ensure clarity.
- **Error Handling**: Implement robust error handling to manage unexpected scenarios.
- **Modding Best Practices**: Follow RimWorld modding best practices, such as using patches and settings windows effectively.

### XML Integration
- **Def Files**: Use XML definition files (`Defs`) to define backstories, traits, and other game elements.
- **Patches**: Use XML patches to modify vanilla game files without altering the original codebase.

## Harmony Patching

### Harmony Patching in Just Better Pawn Generation (Continued)
- **Patching Framework**: Utilize Harmony, a DLL editing framework, to implement patches for modifying vanilla game behavior.
- **Patch Structure**: Create patches that target specific methods in the game's codebase to achieve desired functionality.
- **Resolve References**: Ensure that all referenced types and methods are correctly resolved to avoid runtime errors.

## Suggestions for Copilot

### General Suggestions
- **Consistency**: Maintain consistent coding patterns and conventions throughout the project.
- **Documentation**: Document your code thoroughly to make it easier for others to understand and contribute.
- **Testing**: Regularly test your patches and modifications to ensure they work as intended and do not conflict with other mods.

### Specific Suggestions
- **XML Patches**: When generating XML patches, ensure that they are well-structured and correctly reference the target game elements.
- **Harmony Patches**: When generating Harmony patches, ensure that they are correctly implemented and resolve all necessary references.
- **Settings Windows**: When generating settings windows, ensure that they are user-friendly and provide clear options for mod configuration.

## Example C# Code Snippet

csharp
using HarmonyLib;
using RimWorld;
using Verse;

namespace JustBetterPawnGeneration.HARPatch
{
    [HarmonyPatch(typeof(PawnGenerator), "GeneratePawn")]
    public static class HARPatch
    {
        [HarmonyPrefix]
        public static bool Prefix(ref Pawn pawn)
        {
            // Custom logic to modify pawn generation
            return true; // Continue with the original method
        }
    }
}


## Example XML Patch Snippet

xml
<Defs>
    <TraitDef>
        <defName>Kind</defName>
        <label>Kind</label>
        <description>Able to charm others easily.</description>
        <graphicData>
            <path>UI/Icons/Traits/Kind</path>
        </graphicData>
        <modExtensions>
            <li Class="Mlie.JustBetterPawnGeneration.ModExtension_Trait">
                <socialChatImpact>0.25</socialChatImpact>
            </li>
        </modExtensions>
    </TraitDef>
</Defs>


By following these guidelines and best practices, you can effectively contribute to and maintain the Just Better Pawn Generation (Continued) mod project.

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

