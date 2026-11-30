# Five Repositories for Agent-Assisted Blender Work — Kenonews

Source: [Kenonews's X post](https://x.com/kenonews/status/2127192034117062820).

The post's workflow combines an MCP connector, agent skill instructions, an in-Blender loop, typed Python API stubs, and a Geometry Nodes API. Its descriptions are attributed to the post; review each upstream's current support, security, and compatibility details before installing tools that can execute code in Blender.

| # | Project | Purpose | Upstream | Your individual fork |
|---|---|---|---|---|
| 1 | Blender MCP | Connect an agent to Blender. | [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | [mcp-for-blender](https://github.com/benyamin-persia/mcp-for-blender) |
| 2 | blender-skills | Blender-focused skills for Claude Code, Cursor, and Codex. | [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | [blender-skills](https://github.com/benyamin-persia/blender-skills) |
| 3 | Loopcut | In-Blender agent workflow with visible Python and undo checkpoints (as described by the post). | [Samffprice/loopcut](https://github.com/Samffprice/loopcut) | [loopcut](https://github.com/benyamin-persia/loopcut) |
| 4 | fake-bpy-module | Type information for Blender's Python API. | [nutti/fake-bpy-module](https://github.com/nutti/fake-bpy-module) | [fake-bpy-module](https://github.com/benyamin-persia/fake-bpy-module) |
| 5 | Geometry Script | Python API/workflow for Geometry Nodes. | [carson-katri/geometry-script](https://github.com/carson-katri/geometry-script) | [geometry-script](https://github.com/benyamin-persia/geometry-script) |

The Blender MCP and `arjun988/blender-skills` forks already existed. The other three repositories were forked individually for this post. The skills pack is already documented separately in [Blender Skills — Agent Skill Pack](../blender-skills/README.md); this page records the full five-project source list without creating a duplicate fork.
