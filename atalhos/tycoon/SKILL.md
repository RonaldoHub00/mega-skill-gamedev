---
name: tycoon
description: Build a Roblox tycoon with the Mega Skill guides: visible build progress, income pacing, plots, rebirths and saving.
disable-model-invocation: true
argument-hint: "[the feature]"
---

# /tycoon

Shortcut into Mega Skill. Its guides live in the sibling skill folder `../mega-skill-gamedev/`, next to this skill's base directory.

Task: $ARGUMENTS

1. Read the section "Regras de ouro" (golden rules) in `../mega-skill-gamedev/SKILL.md` and follow it.
2. Read these guides before you answer or write code. Open their `references/` or `scripts/` only when a guide points to them.
   - `../mega-skill-gamedev/guias/generos/roblox-genre-patterns/GUIDE.md`: tycoon patterns: build progress, income pacing, rebirth
   - `../mega-skill-gamedev/guias/generos/simulacao-sandbox/GUIDE.md`: plots, building limits, saving builds
   - `../mega-skill-gamedev/guias/sistemas/roblox-simulator-economy/GUIDE.md`: income per second and upgrade curves
   - `../mega-skill-gamedev/guias/sistemas/roblox-world-building/GUIDE.md`: building the base with code
   - `../mega-skill-gamedev/guias/codigo/roblox-data-stores/GUIDE.md`: saving progress
3. If the task needs something outside this list, find the right guide in the index of `../mega-skill-gamedev/SKILL.md`.
4. Answer in the user's language. If no task was given, ask what they want to build.

If `../mega-skill-gamedev/` does not exist, tell the user to install Mega Skill first:
`git clone https://github.com/RonaldoHub00/mega-skill-gamedev.git ~/.claude/skills/mega-skill-gamedev`
