---
name: houdini-20-5-python-scripting
description: "Houdini 20.5 Python scripting and HOM (Houdini Object Model) reference. Use when writing Houdini Python code, importing the hou module, creating Python SOPs/COPs, viewer states, shelf tools, or looking up hou API classes and functions."
---

# Houdini 20.5 Python Scripting

This skill covers the SideFX Houdini 20.5 Python scripting documentation (`hou` module / HOM).

## Core Frameworks & Mental Models

- **HOM is the Houdini Object Model**: Python API replacing the legacy HScript language.
- **The `hou` module is the root**: All classes, functions, and sub-modules live under `hou` (e.g., `hou.node()`, `hou.Geometry`, `hou.Parm`).
- **Python is available in multiple contexts**: parameter expressions, shelf tools, Python SOPs/COPs, hython, external Python sessions, and viewer states/handles.
- **Geometry access is context-sensitive**: Modify geometry only from inside a Python SOP; read from elsewhere.
- **hou license behavior**: Importing `hou` outside of hython checks out a Houdini license (batch or FX by default).

## Chapter Index

- `ch01-overview` — Overview: Python scripting overview and subtopics
- `ch02-getting-started` — Getting Started: HOM introduction
- `ch03-python-expressions` — Python Expressions: Writing parameter expressions in Python
- `ch04-script-locations` — Script Locations: Where Python scripts can live in Houdini
- `ch05-tool-scripts` — Tool Scripts: Writing Python scripts for shelf/asset tools
- `ch06-cookbook` — Cookbook: HOM cookbook examples
- `ch07-node-user-data` — Node User Data: Storing and retrieving data on nodes
- `ch08-python-sop` — Python SOP: Defining geometry nodes with Python
- `ch09-python-cop` — Python COP: Defining compositing nodes with Python
- `ch10-command-line-scripting` — Command-Line Scripting: Importing hou and hython usage
- `ch11-node-search` — Node Search: Programmatically finding nodes
- `ch12-browser-python` — Browser Python: Scripting Houdini from web pages
- `ch13-rpc` — RPC: Remote Houdini control via Python
- `ch14-python-viewer-states` — Python Viewer States: Custom viewer states in Python
- `ch15-python-viewer-handles` — Python Viewer Handles: Custom viewer handles in Python
- `ch16-hou-api-reference` — hou API Reference: hou package module/class/function index

## How to Use This Skill

- Ask for an overview of a subtopic (e.g., "how to write a Python SOP" or "hou geometry API").
- Ask for a specific `hou` class or function to get its purpose and signature.
- Use the `hou API Reference` chapter to browse the module structure.

## Glossary / Quick Reference

See `glossary.md` for key terms and `cheatsheet.md` for common code snippets.
