---
name: model-3d
description: 3D models in Blender for Roblox with the Mega Skill guides: modeling, UVs, textures, rigging, animation, optimization and export.
disable-model-invocation: true
argument-hint: "[the model you want]"
---

# /model-3d

Shortcut into Mega Skill. Its guides live in the sibling skill folder `../mega-skill-gamedev/`, next to this skill's base directory.

Task: $ARGUMENTS

1. Read the section "Regras de ouro" (golden rules) in `../mega-skill-gamedev/SKILL.md` and follow it.
2. Read these guides before you answer or write code. Open their `references/` or `scripts/` only when a guide points to them.
   - `../mega-skill-gamedev/guias/blender/blender-core/GUIDE.md`: start here: runs Blender code and routes to the right Blender guide
   - `../mega-skill-gamedev/guias/blender/blender-hardsurface-modeling/GUIDE.md`: props, weapons, machines
   - `../mega-skill-gamedev/guias/blender/blender-retopology-uv/GUIDE.md`: clean topology and UVs
   - `../mega-skill-gamedev/guias/blender/blender-pbr-materials/GUIDE.md`: materials
   - `../mega-skill-gamedev/guias/blender/blender-game-optimization/GUIDE.md`: triangle budgets, LODs
   - `../mega-skill-gamedev/guias/blender/blender-export-pipelines/GUIDE.md`: export to Roblox (see its references/roblox.md)
3. If the task needs something outside this list, find the right guide in the index of `../mega-skill-gamedev/SKILL.md`.
4. Answer in the user's language. If no task was given, ask what they want to build.

If `../mega-skill-gamedev/` does not exist, tell the user to install Mega Skill first:
`git clone https://github.com/RonaldoHub00/mega-skill-gamedev.git ~/.claude/skills/mega-skill-gamedev`
