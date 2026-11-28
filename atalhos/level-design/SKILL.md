---
name: level-design
description: Roblox level design with the Mega Skill guides: maps, hubs, zones, spawns, player flow, landmarks, pacing and gating.
disable-model-invocation: true
argument-hint: "[the map or level]"
---

# /level-design

Shortcut into Mega Skill. Its guides live in the sibling skill folder `../mega-skill-gamedev/`, next to this skill's base directory.

Task: $ARGUMENTS

1. Read the section "Regras de ouro" (golden rules) in `../mega-skill-gamedev/SKILL.md` and follow it.
2. Read these guides before you answer or write code. Open their `references/` or `scripts/` only when a guide points to them.
   - `../mega-skill-gamedev/guias/design/roblox-world-level-design/GUIDE.md`: Roblox worlds, hubs, zones, obbies, arenas, spawns
   - `../mega-skill-gamedev/guias/design/level-design/GUIDE.md`: player metrics, ability gates without soft-locks, pacing
   - `../mega-skill-gamedev/guias/sistemas/roblox-world-building/GUIDE.md`: building the map with code: terrain, parts, lighting
   - `../mega-skill-gamedev/guias/vfx/roblox-lighting/GUIDE.md`: lighting that guides the player
   - `../mega-skill-gamedev/guias/codigo/roblox-performance/GUIDE.md`: streaming and part counts for big maps
3. If the task needs something outside this list, find the right guide in the index of `../mega-skill-gamedev/SKILL.md`.
4. Answer in the user's language. If no task was given, ask what they want to build.

If `../mega-skill-gamedev/` does not exist, tell the user to install Mega Skill first:
`git clone https://github.com/RonaldoHub00/mega-skill-gamedev.git ~/.claude/skills/mega-skill-gamedev`
