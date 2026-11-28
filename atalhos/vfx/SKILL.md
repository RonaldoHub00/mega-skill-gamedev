---
name: vfx
description: Roblox visual effects with the Mega Skill guides: particles, beams, trails, highlights, lighting, and effects made in Blender.
disable-model-invocation: true
argument-hint: "[the effect you want]"
---

# /vfx

Shortcut into Mega Skill. Its guides live in the sibling skill folder `../mega-skill-gamedev/`, next to this skill's base directory.

Task: $ARGUMENTS

1. Read the section "Regras de ouro" (golden rules) in `../mega-skill-gamedev/SKILL.md` and follow it.
2. Read these guides before you answer or write code. Open their `references/` or `scripts/` only when a guide points to them.
   - `../mega-skill-gamedev/guias/vfx/roblox-animation-vfx/GUIDE.md`: particles, beams, trails, highlights, effects tied to animations
   - `../mega-skill-gamedev/guias/vfx/roblox-lighting/GUIDE.md`: lighting, atmosphere, post-processing
   - `../mega-skill-gamedev/guias/blender/blender-weather-fx/GUIDE.md`: weather and ambient effects built in Blender
   - `../mega-skill-gamedev/guias/blender/blender-simulation/GUIDE.md`: smoke, cloth and fluid simulated in Blender
   - `../mega-skill-gamedev/guias/codigo/roblox-performance/GUIDE.md`: effect budgets so phones keep their frame rate
3. If the task needs something outside this list, find the right guide in the index of `../mega-skill-gamedev/SKILL.md`.
4. Answer in the user's language. If no task was given, ask what they want to build.

If `../mega-skill-gamedev/` does not exist, tell the user to install Mega Skill first:
`git clone https://github.com/RonaldoHub00/mega-skill-gamedev.git ~/.claude/skills/mega-skill-gamedev`
