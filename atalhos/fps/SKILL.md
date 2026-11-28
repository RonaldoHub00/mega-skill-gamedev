---
name: fps
description: Build a Roblox FPS or shooter with the Mega Skill guides: shooting feel, server-checked hits, weapons and anti-cheat.
disable-model-invocation: true
argument-hint: "[the feature]"
---

# /fps

Shortcut into Mega Skill. Its guides live in the sibling skill folder `../mega-skill-gamedev/`, next to this skill's base directory.

Task: $ARGUMENTS

1. Read the section "Regras de ouro" (golden rules) in `../mega-skill-gamedev/SKILL.md` and follow it.
2. Read these guides before you answer or write code. Open their `references/` or `scripts/` only when a guide points to them.
   - `../mega-skill-gamedev/guias/generos/fps-shooter/GUIDE.md`: the genre playbook: loop, weapons, shooting feel
   - `../mega-skill-gamedev/guias/sistemas/roblox-combat-systems/GUIDE.md`: fair hits and cooldowns
   - `../mega-skill-gamedev/guias/sistemas/roblox-physics/GUIDE.md`: raycasts and projectiles
   - `../mega-skill-gamedev/guias/codigo/roblox-security/GUIDE.md`: hit validation and anti-cheat
   - `../mega-skill-gamedev/guias/ux/game-feel/GUIDE.md`: recoil, impact, feedback
3. If the task needs something outside this list, find the right guide in the index of `../mega-skill-gamedev/SKILL.md`.
4. Answer in the user's language. If no task was given, ask what they want to build.

If `../mega-skill-gamedev/` does not exist, tell the user to install Mega Skill first:
`git clone https://github.com/RonaldoHub00/mega-skill-gamedev.git ~/.claude/skills/mega-skill-gamedev`
