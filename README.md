# Mega Skill Gamedev (Roblox + Blender)

Uma skill só para o Claude Code que ajuda a fazer jogos no Roblox do começo ao fim:

- **Planos:** transformar ideia em plano de 1 página, MVP, marcos e GDD.
- **Gêneros:** ação, aventura, RPG, estratégia/MOBA, FPS, battle royale, simulação/sandbox,
  esportes/corrida, roguelike, cozy, deck-building, obby, tycoon, simulator, terror e mais.
- **Código limpo em Luau:** arquitetura, remotes seguros, DataStore, performance, testes,
  revisão de código, Studio MCP.
- **Sistemas:** combate, inventário, loja, NPC, física, controles, economia, monetização.
- **UI e UX:** HUD, lojas e menus responsivos (celular primeiro), estilo bonito, menus 3D,
  primeira sessão, game feel.
- **VFX e SFX:** partículas, beams, trails, iluminação, áudio no Roblox e mixagem.
- **Blender:** modelar, UV, textura, bake, rig, animar, roupa, cabelo, otimizar e exportar
  para o Roblox. Os scripts foram testados no Blender 5.3.

## Por que uma skill só?

O Claude carrega só a descrição curta da skill em cada conversa (uns 200 tokens). Quando você
pede algo, o roteador (`SKILL.md`) abre **apenas** o guia certo. Instalar 80 skills separadas
custaria milhares de tokens em toda conversa.

## Instalar (Claude Code)

**Windows (PowerShell):**
```powershell
git clone https://github.com/RonaldoHub00/mega-skill-gamedev.git "$env:USERPROFILE\.claude\skills\mega-skill-gamedev"
```

**macOS / Linux:**
```bash
git clone https://github.com/RonaldoHub00/mega-skill-gamedev.git ~/.claude/skills/mega-skill-gamedev
```

Depois reinicie o Claude Code. Para atualizar: `git pull` dentro dessa pasta.

Se você já tem outras skills de Roblox instaladas, considere tirá-las. Skills repetidas
confundem o Claude e gastam tokens.

## Atalhos: /vfx, /sfx, /fps...

Além da skill principal (que escolhe o guia sozinha), o pacote traz 20 skills-atalho para você chamar direto:

- **Áreas:** `/vfx`, `/sfx`, `/model-3d`, `/ui`, `/ux`, `/level-design`, `/luau`, `/game-plan`
- **Gêneros:** `/fps`, `/simulator`, `/tycoon`, `/rpg`, `/obby`, `/battle-royale`, `/tower-defense`, `/horror`, `/roguelike`, `/cozy`, `/action`, `/survival`

Exemplo: `/vfx a golden slash that cracks the ground`. Cada atalho abre só os guias daquela área. Eles só rodam quando você chama, então não gastam tokens fixos por conversa.

Para instalar, depois de instalar a skill principal, copie a pasta `atalhos` para a pasta de skills:

**Windows (PowerShell):**
```powershell
Copy-Item -Recurse "$env:USERPROFILE\.claude\skills\mega-skill-gamedev\atalhos\*" "$env:USERPROFILE\.claude\skills\"
```

**macOS / Linux:**
```bash
cp -r ~/.claude/skills/mega-skill-gamedev/atalhos/* ~/.claude/skills/
```

Reinicie o Claude Code. Os atalhos precisam que a skill principal continue em `.claude/skills/mega-skill-gamedev`. (`/model-3d` não se chama `/model` porque esse nome já é um comando do Claude Code.)

## Recomendado

- **Roblox Studio MCP** ligado, para o Claude mexer no seu jogo aberto e testar. No Studio:
  Assistant > ... > Manage MCP Servers > Quick connect > Claude Code.
- **Blender 5.2 ou mais novo** para os guias de Blender.

## Exemplos de pedido

- "Quero fazer um jogo cozy de pesca no Roblox. Monta o plano."
- "Cria um sistema de espada com combo, efeito e som, seguro contra exploit."
- "Faz uma loja de pets bonita que funcione no celular."
- "Modela um baú low poly no Blender e exporta para o Roblox."
- "Revisa esse script e me diz o que está errado."

## Créditos

Este pacote junta guias abertos de EL4CTEO, AshExplained, TabooHarmony, gamedev-skills,
momentumcash e Izzy. Tudo está listado em [CREDITS.md](CREDITS.md), com as licenças em
`licencas/`.
