---
name: luau
description: Clean, safe Roblox Luau with the Mega Skill guides: strict typing, architecture, remotes, anti-exploit and code review.
disable-model-invocation: true
argument-hint: "[the code task or file]"
---

# /luau

Shortcut into Mega Skill. Its guides live in the sibling skill folder `../mega-skill-gamedev/`, next to this skill's base directory.

Task: $ARGUMENTS

1. Read the section "Regras de ouro" (golden rules) in `../mega-skill-gamedev/SKILL.md` and follow it.
2. Read these guides before you answer or write code. Open their `references/` or `scripts/` only when a guide points to them.
   - `../mega-skill-gamedev/guias/codigo/roblox-luau/GUIDE.md`: modern strict Luau
   - `../mega-skill-gamedev/guias/codigo/roblox-architecture/GUIDE.md`: where code lives, client vs server
   - `../mega-skill-gamedev/guias/codigo/roblox-networking/GUIDE.md`: remotes and replication
   - `../mega-skill-gamedev/guias/codigo/roblox-security/GUIDE.md`: never trust the client
   - `../mega-skill-gamedev/guias/codigo/roblox-code-review/GUIDE.md`: review checklist and deprecated APIs
3. If the task needs something outside this list, find the right guide in the index of `../mega-skill-gamedev/SKILL.md`.
4. Answer in the user's language. If no task was given, ask what they want to build.

If `../mega-skill-gamedev/` does not exist, tell the user to install Mega Skill first:
`git clone https://github.com/RonaldoHub00/mega-skill-gamedev.git ~/.claude/skills/mega-skill-gamedev`
