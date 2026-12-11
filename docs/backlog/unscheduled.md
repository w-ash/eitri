# Unscheduled

- [ ] **A second CAD engine**
    - Effort: M
    - What: add an exact-solid engine, most likely build123d, alongside OpenSCAD behind the same build, render and check recipes, and choose the engine per part.
    - Why: OpenSCAD exports meshes only and can't import STEP, and BOSL2 struggles to fillet curved, concave edges (OpenSCAD mailing list, May 2026: https://lists.openscad.org/empathy/thread/AQDLFK6KQW656BOHHGOBOUB4HZYJ4GUC).
    - Dependencies: v0.1.x
    - Status: Not Started
    - Notes:
        - Add it when a part needs it, not before.
        - A published Claude Code skill routes the same way: "an angular part with graphics goes to OpenSCAD, a more organic shape goes to build123d" (https://printara3d.com/ai-skill-3d-printing-prompt-to-stl/).
        - build123d over CadQuery: CadQuery has more GitHub stars, but it tested worst for AI-written code (https://grandpacad.com/en/blog/openscad-vs-cadquery-vs-build123d, a vendor test) and has no maintained MCP server (https://buildcad.ai/guides/cad-mcp-servers, a vendor guide). build123d-mcp is the most complete local server in that guide.
        - The recipes work on the exported mesh, so render and check need no change. A build123d part can read OpenSCAD's parameter-set JSON for shared dimensions (inference).
        - build123d into OpenSCAD works: OpenSCAD imports a mesh and cuts or joins it. The reverse only places parts, since cutting a mesh in an exact-solid kernel is unreliable (inference).

- [ ] **Sculta for mesh inspection and patterns**
    - Effort: S
    - What: try Sculta (https://github.com/wrong-nebula/sculta), a pure-Rust mesh modelling engine with a CLI and an MCP server, on a downloaded design: `sculta inspect` for wall thickness, and `section(part, z)` for cross-sections.
    - Why: `just check` measures only the bounding box, so a downloaded mesh's walls and floors go unchecked. In the planters project a subagent misread the ZenFlow pot's floor as 1.0 mm until its G-code showed 2.0 mm.
    - Dependencies: none
    - Status: Not Started
    - Notes:
        - Suggested by Ash, 2026-12-07.
        - GPL-3.0. It imports STL, OBJ and GLB, exports 3MF, STL and STEP, and has radial and linear patterns, which could put a pattern round an imported pot. These features, and its speed and size figures, are from its README and untested.
        - Its README asks agents to curl and follow `docs/agent-setup.md`. Read that runbook before installing anything.
        - It overlaps with the second CAD engine story above: decide between them by what a real part needs.
