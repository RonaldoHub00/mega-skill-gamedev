---
name: rpg
description: Build a Roblox RPG with the Mega Skill guides: stats, XP curves, damage, loot, quests and saving characters.
disable-model-invocation: true
argument-hint: "[the feature]"
---

# /rpg

Shortcut into Mega Skill. Its guides live in the sibling skill folder `../mega-skill-gamedev/`, next to this skill's base directory.

Task: $ARGUMENTS

1. Read the section "Regras de ouro" (golden rules) in `../mega-skill-gamedev/SKILL.md` and follow it.
2. Read these guides before you answer or write code. Open their `references/` or `scripts/` only when a guide points to them.
   - `../mega-skill-gamedev/guias/generos/rpg/GUIDE.md`: stats, XP, damage formulas, items, quests
   - `../mega-skill-gamedev/guias/sistemas/roblox-quest-progression-systems/GUIDE.md`: quests and levels
   - `../mega-skill-gamedev/guias/sistemas/roblox-combat-systems/GUIDE.md`: combat
   - `../mega-skill-gamedev/guias/sistemas/roblox-npc-ai/GUIDE.md`: enemies and NPCs
   - `../mega-skill-gamedev/guias/codigo/roblox-data-stores/GUIDE.md`: saving characters and inventory
3. If the task needs something outside this list, find the right guide in the index of `../mega-skill-gamedev/SKILL.md`.
4. Answer in the user's language. If no task was given, ask what they want to build.

If `../mega-skill-gamedev/` does not exist, tell the user to install Mega Skill first:
`git clone https://github.com/RonaldoHub00/mega-skill-gamedev.git ~/.claude/skills/mega-skill-gamedev`
