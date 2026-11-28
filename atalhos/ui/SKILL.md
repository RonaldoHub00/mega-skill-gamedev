---
name: ui
description: Roblox UI with the Mega Skill guides: HUDs, shops and menus that work on phones, styled to look like a front-page game.
disable-model-invocation: true
argument-hint: "[the screen or menu]"
---

# /ui

Shortcut into Mega Skill. Its guides live in the sibling skill folder `../mega-skill-gamedev/`, next to this skill's base directory.

Task: $ARGUMENTS

1. Read the section "Regras de ouro" (golden rules) in `../mega-skill-gamedev/SKILL.md` and follow it.
2. Read these guides before you answer or write code. Open their `references/` or `scripts/` only when a guide points to them.
   - `../mega-skill-gamedev/guias/ui/roblox-ui/GUIDE.md`: layout, scale vs offset, safe areas, touch and gamepad
   - `../mega-skill-gamedev/guias/ui/momentum-ui-style/GUIDE.md`: visual style, juice, avoiding the generic AI look
   - `../mega-skill-gamedev/guias/ui/immersive-ui/GUIDE.md`: menus that float in 3D
   - `../mega-skill-gamedev/guias/ux/game-ui-ux/GUIDE.md`: hierarchy and menu flow
3. If the task needs something outside this list, find the right guide in the index of `../mega-skill-gamedev/SKILL.md`.
4. Answer in the user's language. If no task was given, ask what they want to build.

If `../mega-skill-gamedev/` does not exist, tell the user to install Mega Skill first:
`git clone https://github.com/RonaldoHub00/mega-skill-gamedev.git ~/.claude/skills/mega-skill-gamedev`
