# DCC Python Skills

A collection of [Agent Skills](https://github.com/agentskills/agentskills) for DCC (Digital Content Creation) tools, extracted and organized from official documentation. Use them in OpenCode, Claude Code, GitHub Copilot CLI, or any Agent Skills-compatible client to quickly look up Python commands and scripting patterns.

> [中文版 →](./README.md)

## Included Skills

| Skill | Slug | Source | Description |
|-------|------|--------|-------------|
| Maya 2024 Python Commands | `maya-2024-python-commands` | Autodesk Maya 2024.2 `CommandsPython` docs | Quick reference for `maya.cmds` commands, flags, return values, and examples |
| Houdini 20.5 Python Scripting | `houdini-20-5-python-scripting` | SideFX Houdini 20.5 `hom/` docs | Reference for the `hou` module, Python SOPs/COPs, viewer states, and scripting patterns |

## Auto-activation (recommended)

If you open this repository directly in OpenCode, the root [`AGENTS.md`](./AGENTS.md) tells OpenCode to **automatically load the relevant skill** whenever the conversation involves Houdini or Maya Python scripting, tools, plugins, digital assets, geometry processing, rendering, dynamics, UI, etc.

So in most cases you don't need to type a slash command; OpenCode will consult the documented APIs here first.

## Install into OpenCode

Copy the skill directories into your OpenCode skills folder:

```bash
# Windows
xcopy /E /I /Y "skills\maya-2024-python-commands" "%USERPROFILE%\.config\opencode\skills\maya-2024-python-commands"
xcopy /E /I /Y "skills\houdini-20-5-python-scripting" "%USERPROFILE%\.config\opencode\skills\houdini-20-5-python-scripting"

# macOS / Linux
cp -r "skills/maya-2024-python-commands" "$HOME/.config/opencode/skills/"
cp -r "skills/houdini-20-5-python-scripting" "$HOME/.config/opencode/skills/"
```

Then in any OpenCode session:

- `/maya-2024-python-commands` — load the Maya skill overview
- `/maya-2024-python-commands ch22-modeling-polygons` — load a specific chapter
- `/houdini-20-5-python-scripting` — load the Houdini skill overview
- `/houdini-20-5-python-scripting ch16-hou-api-reference` — load the hou API reference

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
    ├── maya-2024-python-commands/    # Maya 2024 Python commands skill
    │   ├── SKILL.md
    │   ├── chapters/
    │   ├── cheatsheet.md
    │   ├── glossary.md
    │   └── patterns.md
    └── houdini-20-5-python-scripting/  # Houdini 20.5 Python scripting skill
        ├── SKILL.md
        ├── chapters/
        ├── cheatsheet.md
        ├── glossary.md
        └── patterns.md
```

## How to Regenerate

The original documentation sources are **not** included in this repository (see `.gitignore`). To regenerate the skills from scratch:

1. Obtain the Maya 2024.2 `CommandsPython` HTML docs and place them at:
   `Autodesk Maya 2024.2/CommandsPython/`

2. Download the Houdini 20.5 core Python docs from `https://www.sidefx.com/docs/houdini20.5/hom/` and place them at:
   `Houdini/20.5.278/docs/`

3. Use the [book-to-skill](https://github.com/virgiliojr94/book-to-skill) tool to convert each source directory into the corresponding `skills/<slug>/` directory.

## License & Attribution

- The skill files in this repository are generated transformations of official documentation for learning and technical reference purposes.
- Maya is a trademark of Autodesk, Inc.
- Houdini is a trademark of SideFX.
- Respect the original vendors' terms of use when redistributing or regenerating from their documentation.
