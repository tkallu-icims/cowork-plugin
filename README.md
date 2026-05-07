# Cowork OS

A GitHub Copilot CLI plugin that handles workspace setup, memory management, and subfolder creation.

## What's included

**`/cowork-os:begin` skill**
One-time setup flow for a new workspace. Runs a guided setup interview, collects your preferences, and creates `AGENTS.md` and `MEMORY.md` in the current folder. Transitions into building your first subfolder.

**`memory-create` skill**
Triggered by phrases like "remember this," "make a note," "log this," or "don't forget." Writes entries to `MEMORY.md`, checks for contradictions before saving, and confirms when done.

**`memory-delete` skill**
Triggered by phrases like "forget that," "remove that from memory," or "clear my memory." Handles targeted deletion or full wipes, always confirms before making changes.

**`subfolders` skill**
Triggered when you ask to create a new folder or project space. Runs a short interview (purpose, name, location, identity override, memory isolation), then creates the subfolder with its own `AGENTS.md` and `MEMORY.md`.

## Installation

```bash
copilot plugin install ./cowork-os-plugin
```

Verify it loaded:

```bash
copilot plugin list
```

## How to use

1. Navigate to your workspace folder in the terminal
2. Start a Copilot CLI session and run `/cowork-os:begin` to initialize the workspace
3. Memory and subfolder skills activate automatically from natural language — no commands needed

## File structure created

```
your-workspace/
├── AGENTS.md        # Workspace instructions + your User Profile (auto-loaded by Copilot)
├── MEMORY.md        # Persistent memory for this workspace
└── your-subfolder/
    ├── AGENTS.md    # Subfolder instructions + identity override (if set)
    └── MEMORY.md    # Isolated memory for this subfolder
```

## Plugin structure

```
cowork-os-plugin/
├── plugin.json              # Copilot CLI manifest
├── README.md
└── skills/
    ├── begin/
    │   └── SKILL.md         # Workspace initialization skill
    ├── memory-create/
    │   └── SKILL.md         # Write entries to MEMORY.md
    ├── memory-delete/
    │   └── SKILL.md         # Remove entries from MEMORY.md
    └── subfolders/
        └── SKILL.md         # Create subfolders with isolated context
```

## Migrated from Claude CoWork

This plugin was originally built for Claude CoWork and has been adapted for GitHub Copilot CLI. Key changes:

- `plugin.json` at root replaces `.claude-plugin/plugin.json`
- `commands/begin.md` converted to `skills/begin/SKILL.md`
- `AskUserQuestion` (Claude Code-specific) replaced with conversational prompting
- Claude Settings → Personal Preferences replaced by a `## User Profile` section embedded in `AGENTS.md`
- `CLAUDE.md` replaced by `AGENTS.md` — Copilot CLI auto-loads `AGENTS.md` as always-on context; `CLAUDE.md` is Claude Code-specific and not read by Copilot
