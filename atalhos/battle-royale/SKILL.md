---
name: battle-royale
description: Build a Roblox battle royale with the Mega Skill guides: lobby and matches, loot, shrinking zone, weapons and performance.
disable-model-invocation: true
argument-hint: "[the feature]"
---

# /battle-royale

Shortcut into Mega Skill. Its guides live in the sibling skill folder `../mega-skill-gamedev/`, next to this skill's base directory.

Task: $ARGUMENTS

1. Read the section "Regras de ouro" (golden rules) in `../mega-skill-gamedev/SKILL.md` and follow it.
2. Read these guides before you answer or write code. Open their `references/` or `scripts/` only when a guide points to them.
   - `../mega-skill-gamedev/guias/generos/battle-royale/GUIDE.md`: loop, zone pacing, MVP, pitfalls
   - `../mega-skill-gamedev/guias/generos/fps-shooter/GUIDE.md`: weapons and shooting
   - `../mega-skill-gamedev/guias/sistemas/roblox-teleport-matchmaking/GUIDE.md`: lobby to match servers
   - `../mega-skill-gamedev/guias/codigo/roblox-security/GUIDE.md`: server-checked loot and damage
   - `../mega-skill-gamedev/guias/codigo/roblox-performance/GUIDE.md`: big maps on phones
3. If the task needs something outside this list, find the right guide in the index of `../mega-skill-gamedev/SKILL.md`.
4. Answer in the user's language. If no task was given, ask what they want to build.

If `../mega-skill-gamedev/` does not exist, tell the user to install Mega Skill first:
`git clone https://github.com/RonaldoHub00/mega-skill-gamedev.git ~/.claude/skills/mega-skill-gamedev`
