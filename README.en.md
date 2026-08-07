<div align="center">

# DCC Python Skills

A collection of [Agent Skills](https://github.com/agentskills/agentskills) for DCC (Digital Content Creation) tools, extracted and organized from official documentation. Use them in OpenCode, Claude Code, GitHub Copilot CLI, or any Agent Skills-compatible client to quickly look up Python commands and scripting patterns.

</div>

> [中文版 →](./README.md)

## Included Skills

| Skill | Slug | Source | Description |
|-------|------|--------|-------------|
| Maya 2024 Python Commands | `maya-2024-python-commands` | Autodesk Maya 2024.2 `CommandsPython` docs | Quick reference for `maya.cmds` commands, flags, return values, and examples |
| Maya 2018 Python Commands | `maya-2018-python-commands` | Autodesk Maya 2024.2 docs filtered to Maya 2018 | Quick reference for `maya.cmds` commands, flags, return values, and examples (2018-compatible) |
| Houdini 20.5 Python Scripting | `houdini-20-5-python-scripting` | SideFX Houdini 20.5 `hom/` docs | Reference for the `hou` module, Python SOPs/COPs, viewer states, and scripting patterns |
| Unreal Engine 5.3 Python Scripting | `unreal-engine-5-3-python-scripting` | Local UE 5.3.2 `unreal` module reflected API | Reference for common UE5 Python editor scripting, tool development, and content automation |

## Auto-activation (recommended)

If you open this repository directly in OpenCode, the root [`AGENTS.md`](./AGENTS.md) tells OpenCode to **automatically load the relevant skill** whenever the conversation involves Houdini, Maya, or Unreal Engine Python scripting, tools, plugins, digital assets, geometry processing, rendering, dynamics, UI, etc.

So in most cases you don't need to type a slash command; OpenCode will consult the documented APIs here first.

## Install into OpenCode

Copy the skill directories into your OpenCode skills folder:

```bash
# Windows
xcopy /E /I /Y "skills\maya-2024-python-commands" "%USERPROFILE%\.config\opencode\skills\maya-2024-python-commands"
xcopy /E /I /Y "skills\maya-2018-python-commands" "%USERPROFILE%\.config\opencode\skills\maya-2018-python-commands"
xcopy /E /I /Y "skills\houdini-20-5-python-scripting" "%USERPROFILE%\.config\opencode\skills\houdini-20-5-python-scripting"
xcopy /E /I /Y "skills\unreal-engine-5-3-python-scripting" "%USERPROFILE%\.config\opencode\skills\unreal-engine-5-3-python-scripting"

# macOS / Linux
cp -r "skills/maya-2024-python-commands" "$HOME/.config/opencode/skills/"
cp -r "skills/maya-2018-python-commands" "$HOME/.config/opencode/skills/"
cp -r "skills/houdini-20-5-python-scripting" "$HOME/.config/opencode/skills/"
cp -r "skills/unreal-engine-5-3-python-scripting" "$HOME/.config/opencode/skills/"
```

Then in any OpenCode session:

- `/maya-2024-python-commands` — load the Maya 2024 skill overview
- `/maya-2024-python-commands ch22-modeling-polygons` — load a Maya 2024 chapter
- `/maya-2018-python-commands` — load the Maya 2018 skill overview
- `/maya-2018-python-commands ch22-modeling-polygons` — load a Maya 2018 chapter
- `/houdini-20-5-python-scripting` — load the Houdini skill overview
- `/houdini-20-5-python-scripting ch27-api-geometry` — load the geometry API reference chapter
- `/unreal-engine-5-3-python-scripting` — load the UE5 skill overview
- `/unreal-engine-5-3-python-scripting ch03-editor-utilities` — load the editor utilities chapter

## For Other Agents

These skills follow the open Agent Skills standard. They also work with:

- Claude Code: `~/.claude/skills/`
- GitHub Copilot CLI: `~/.copilot/skills/` or `~/.agents/skills/`
- Amp: `~/.config/agents/skills/`

## Repository Structure

```text
.
├── AGENTS.md
├── .gitignore
├── README.md
├── README.en.md
└── skills/
    ├── maya-2024-python-commands/        # Maya 2024 Python commands skill
    │   ├── SKILL.md
    │   ├── chapters/
    │   ├── cheatsheet.md
    │   ├── glossary.md
    │   └── patterns.md
    ├── maya-2018-python-commands/        # Maya 2018 Python commands skill
    │   ├── SKILL.md
    │   ├── chapters/
    │   ├── cheatsheet.md
    │   ├── glossary.md
    │   └── patterns.md
    ├── houdini-20-5-python-scripting/    # Houdini 20.5 Python scripting skill
    │   ├── SKILL.md
    │   ├── chapters/
    │   ├── cheatsheet.md
    │   ├── glossary.md
    │   └── patterns.md
    └── unreal-engine-5-3-python-scripting/  # Unreal Engine 5.3 Python scripting skill
        ├── SKILL.md
        ├── chapters/
        ├── cheatsheet.md
        ├── glossary.md
        └── patterns.md
```

## License & Attribution

- The skill files in this repository are generated transformations of official documentation for learning and technical reference purposes.
- Maya is a trademark of Autodesk, Inc.
- Houdini is a trademark of SideFX.
- Unreal Engine is a trademark of Epic Games, Inc.
- Respect the original vendors' terms of use when redistributing or regenerating from their documentation.
