# roblox-game-helper — Claude / OpenCode Skill

A skill specialized in complete Roblox game creation in Luau, "Low-Poly Studs & Cartoon Chunky" art direction. **All files are `.md`**; Luau code lives in ` ```lua ` blocks inside the Markdown files.

## Installation

This folder is already in the right place for project-level use:

```
Default Project/
└── .claude/skills/roblox-game-helper/     ← this skill (Claude Code / OpenCode, project level)
    ├── SKILL.md                            ← entry point loaded by the agent
    ├── README.md                           ← this file
    ├── references/                         ← reference docs (art direction, DataStore, genres...)
    ├── templates/
    │   ├── server/                         ← ready-to-paste server Luau (in .md)
    │   ├── shared/                         ← ReplicatedStorage ModuleScripts (in .md)
    │   ├── client/                         ← StarterPlayerScripts LocalScripts (in .md)
    │   ├── ui-specs/                       ← exact UI specs (HUD, Shop, Index...)
    │   └── examples/genres/                ← complete examples per genre
    └── assets/icons/                       ← chunky icon specs to import
```

For global use (all sessions), copy/move this folder to your machine's global skills folder (e.g. `%USERPROFILE%\.claude\skills\roblox-game-helper\`), without duplicating the project copy.

## Usage

Just ask, in plain language:

- "Make me a Roblox tycoon with a shop, a pet index and daily rewards"
- "Add a secure DataStore system to my simulator"
- "Create the shop UI in Cartoon Chunky style, mobile included"

The agent will answer in the order mandated by `SKILL.md`: Explorer tree → complete Luau code → exact UI properties → icons → test checklist.

## Pasting templates into Roblox Studio

Every `.luau`-code file in `templates/` is a `.md` file stating its destination on the first line, e.g.:

```lua
-- Destination: ServerScriptService ▸ Server ▸ Services ▸ DataManager (Script)
```

Create the matching folders in the Explorer, paste the code, replace asset IDs/prices with your own (search for `REPLACE_ME` / `TODO` in the files).
