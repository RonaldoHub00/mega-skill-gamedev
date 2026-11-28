---
name: obby
description: Build a Roblox obby or platformer with the Mega Skill guides: jump feel, checkpoints, stage design and fast retries.
disable-model-invocation: true
argument-hint: "[the feature or stage]"
---

# /obby

Shortcut into Mega Skill. Its guides live in the sibling skill folder `../mega-skill-gamedev/`, next to this skill's base directory.

Task: $ARGUMENTS

1. Read the section "Regras de ouro" (golden rules) in `../mega-skill-gamedev/SKILL.md` and follow it.
2. Read these guides before you answer or write code. Open their `references/` or `scripts/` only when a guide points to them.
   - `../mega-skill-gamedev/guias/generos/platformer/GUIDE.md`: jump feel and stage design
   - `../mega-skill-gamedev/guias/generos/roblox-genre-patterns/GUIDE.md`: obby patterns: fast retries, checkpoints, cosmetics
   - `../mega-skill-gamedev/guias/design/roblox-world-level-design/GUIDE.md`: stage layout and difficulty flow
   - `../mega-skill-gamedev/guias/sistemas/roblox-game-systems/GUIDE.md`: checkpoints
   - `../mega-skill-gamedev/guias/sistemas/roblox-physics/GUIDE.md`: moving parts and kill bricks
3. If the task needs something outside this list, find the right guide in the index of `../mega-skill-gamedev/SKILL.md`.
4. Answer in the user's language. If no task was given, ask what they want to build.

If `../mega-skill-gamedev/` does not exist, tell the user to install Mega Skill first:
`git clone https://github.com/RonaldoHub00/mega-skill-gamedev.git ~/.claude/skills/mega-skill-gamedev`
