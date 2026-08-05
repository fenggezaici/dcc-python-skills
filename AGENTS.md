# Agent Instructions

This repository contains Agent Skills for DCC (Digital Content Creation) Python scripting.

## Auto-activation rules

Whenever a user question or task involves one of the topics below, **automatically load the corresponding skill** without waiting for the user to type the slash command.

| Topic | Skill to load | Slash command fallback |
|-------|---------------|------------------------|
| Houdini Python scripting, HOM, `hou` module, Python SOP/COP, viewer states, handles, shelf tools, digital assets (HDA), Solaris, dynamics, geometry processing, parameter scripting, rendering, VEX interop, or Houdini plugin/tool development | `houdini-20-5-python-scripting` | `/houdini-20-5-python-scripting` |
| Maya Python scripting, `maya.cmds`, MEL-to-Python, modeling, animation, rigging, rendering, effects (nCloth, nHair, fluids, paint effects), UI, or Maya plugin/tool development | `maya-2024-python-commands` | `/maya-2024-python-commands` |

## How to load a skill

In OpenCode, Claude Code, or other Agent Skills-compatible clients:

- `/houdini-20-5-python-scripting`
- `/houdini-20-5-python-scripting ch27-api-geometry`
- `/maya-2024-python-commands`
- `/maya-2024-python-commands ch22-modeling-polygons`

## Response behavior

When one of the skills is loaded:

1. Prefer answers based on the skill's documented API signatures, flags, return values, and examples.
2. If the user asks for code, generate working Python snippets that match the documented API.
3. If the user asks for "the right command/function for X", search the relevant chapter (cheatsheet, glossary, or module chapter) before answering.
4. When unsure about a specific API detail, say so and point the user to the relevant chapter file in `skills/<slug>/chapters/`.

## Repository layout

```text
skills/
├── maya-2024-python-commands/
└── houdini-20-5-python-scripting/
```

Each skill follows the open [Agent Skills](https://github.com/agentskills/agentskills) standard.
