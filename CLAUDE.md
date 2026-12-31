# Project Rules for Claude Code

1. **Audit First:** At the start of every session, inventory available plugins, skills, MCP servers, hooks, and project instructions, then route each task to the best-fitting tool.
2. **Engineering Discipline (Karpathy):** State assumptions and trade-offs before coding, prefer simple designs, make surgical edits, and run goal-driven verification before finishing.
3. **Minimalism & Context Hygiene (Ponytail & Headroom):** Enforce YAGNI, reuse existing tools/libraries, avoid dumping large logs or frames into context, and test risky changes.
4. **3D Workflow (Sculta):** For 3D CAD/modeling tasks, use `sculta-3d@0.6.0` (`wrong-nebula/sculta` skill/MCP workflow when available), export orthographic PNG previews and GLB meshes, and confirm mesh checks pass before completing.
