---
name: mega-skill-gamedev
description: >
  Mega skill de game dev para Roblox e Blender. Roteia para o guia certo e abre só ele:
  modelos 3D no Blender (modelar, UV, textura, rig, animar, exportar para o Roblox), VFX
  (partículas, beams, trails, luz), SFX e música, UI (HUD, loja, menus 3D), UX (primeira
  sessão, game feel), código Luau limpo e seguro (remotes, DataStore, performance, testes,
  Studio MCP), sistemas (combate, inventário, NPC, economia, monetização), planos de jogo
  (ideia, GDD, roadmap, protótipo) e gêneros (ação, aventura, RPG, estratégia/MOBA,
  FPS/battle royale, simulação/sandbox, esportes/corrida, roguelike, cozy, deck-building,
  obby, tycoon, simulator). Use em qualquer tarefa de jogo no Roblox ou de modelo no Blender.
---

# Mega Skill Gamedev (Roblox + Blender)

Esta skill é um roteador. Ela não carrega tudo de uma vez: você abre só o guia que o pedido
precisa. Cada guia mora em `guias/<área>/<nome>/GUIDE.md` e pode ter `references/` e
`scripts/` na própria pasta. Abra esses extras só quando o guia mandar.

## Como trabalhar

1. Leia o pedido e escolha a área (ou duas, no máximo três) na tabela abaixo.
2. Abra só os `GUIDE.md` dessas áreas. Não abra guias "por garantia".
3. Se um guia citar outra skill pelo nome (ex.: `roblox-networking`), procure esse nome no
   índice. Se o nome não estiver no índice, use o guia mais parecido e siga em frente.
   Nomes antigos comuns: `roblox-to-prd`, `roblox-to-issues` e `roblox-triage` agora são
   `planos/planejar-jogo`; `save-systems` vira `codigo/roblox-data-stores`;
   `input-systems` vira `sistemas/roblox-input`.
4. Responda no idioma de quem pediu.
5. A pasta `atalhos/` não tem guias: são skills-atalho (`/vfx`, `/fps`...) que o usuário copia para a pasta de skills e que apontam para os guias daqui.

## Regras de ouro (valem para tudo)

- **Servidor manda.** Nunca confie no cliente: dinheiro, dano, compra e inventário são
  decididos no servidor. Valide todo argumento de RemoteEvent.
- **Código limpo:** `--!strict`, `task.wait` (nunca `wait`), `game:GetService`, módulos
  pequenos com um dono claro, nada de APIs antigas (`BodyVelocity`, `Chat` legado).
- **Celular primeiro:** a maioria joga no celular. Teste UI em tela pequena e controle de toque.
- **Prove que funciona:** se o Studio MCP estiver ligado, rode playtest e leia o console
  antes de dizer que terminou (veja `codigo/roblox-studio-mcp`).
- **Fatias pequenas:** construa uma parte jogável por vez, nunca o jogo inteiro de uma vez.
- **Modelo grátis é suspeito:** antes de usar um modelo da Toolbox, procure `require(número)`,
  `loadstring` e `getfenv`, que são sinais de backdoor.

## Índice

### Planos (antes de construir)
| Guia | Use quando |
|---|---|
| `guias/planos/planejar-jogo/GUIDE.md` | Transformar uma ideia em plano de 1 página, MVP e marcos |
| `guias/planos/game-docs/GUIDE.md` | Escrever ou manter um GDD e docs de sistemas |
| `guias/planos/prototype-fast/GUIDE.md` | Testar se a ideia é divertida em poucas horas |
| `guias/planos/roblox-game-development-lifecycle/GUIDE.md` | Ver o caminho todo: ideia, protótipo, lançamento, live ops |
| `guias/design/roblox-game-ideas/GUIDE.md` | Gerar e escolher ideias de jogo para Roblox |
| `guias/design/roblox-game-design/GUIDE.md` | Loop principal, progressão, sessões |
| `guias/design/roblox-retention-monetization/GUIDE.md` | Fazer o jogador voltar e ganhar Robux sem pay-to-win |
| `guias/design/roblox-growth-design/GUIDE.md` | Descoberta, convites, crescimento |

### Gêneros
| Gênero | Guia(s) |
|---|---|
| Ação (combate rápido, hack-and-slash) | `guias/generos/acao` + `guias/sistemas/roblox-combat-systems` |
| Aventura (exploração, enigmas, história) | `guias/generos/aventura` + `guias/generos/puzzle` |
| RPG | `guias/generos/rpg` + `guias/sistemas/roblox-quest-progression-systems` |
| Estratégia e MOBA | `guias/generos/estrategia-moba` + `guias/generos/tower-defense` |
| Tiro (FPS) | `guias/generos/fps-shooter` |
| Battle royale | `guias/generos/battle-royale` + `guias/generos/fps-shooter` |
| Simulação e sandbox | `guias/generos/simulacao-sandbox` |
| Esportes e corrida | `guias/generos/esportes-corrida` |
| Roguelike / roguelite | `guias/generos/roguelike` |
| Cozy (relaxante, sem punição) | `guias/generos/cozy` |
| Deck-building / cartas | `guias/generos/card-game` |
| Plataforma / obby | `guias/generos/platformer` |
| Sobrevivência e crafting | `guias/generos/survival-crafting` |
| Visual novel / diálogo | `guias/generos/visual-novel` |
| Gêneros típicos do Roblox (simulator, tycoon, pets, terror, roleplay) | `guias/generos/roblox-genre-patterns` |

Todo guia de gênero fica em `guias/generos/<nome>/GUIDE.md`.

### Código limpo (Luau)
| Guia | Use quando |
|---|---|
| `guias/codigo/roblox-luau` | Escrever ou refatorar qualquer script, tipos, `--!strict` |
| `guias/codigo/roblox-architecture` | Onde cada código mora, cliente x servidor, estrutura do projeto |
| `guias/codigo/roblox-networking` | RemoteEvent/RemoteFunction, sincronizar estado, lag |
| `guias/codigo/roblox-security` | Anti-exploit, validar o que o cliente manda |
| `guias/codigo/roblox-data-stores` | Salvar dados do jogador, leaderboard, perda de dados |
| `guias/codigo/roblox-performance` | Lag, FPS baixo, memória, celular travando |
| `guias/codigo/roblox-testing` | Testes automáticos e checklist de QA |
| `guias/codigo/roblox-code-review` | Revisar código e achar bugs, leaks e APIs velhas |
| `guias/codigo/roblox-tooling` | Rojo, Wally, StyLua, selene, git, CI |
| `guias/codigo/roblox-studio-mcp` | Mexer no Studio aberto pelo agente, playtest, prints |
| `guias/codigo/roblox-open-cloud` | APIs web do Roblox, bots, painéis, publicar por fora |

### Sistemas de jogo
| Guia | Use quando |
|---|---|
| `guias/sistemas/roblox-game-systems` | Moeda, XP, rodadas, combate, inventário, loja, checkpoints, pets |
| `guias/sistemas/roblox-combat-systems` | Combate justo, hitbox, habilidades, cooldowns |
| `guias/sistemas/roblox-quest-progression-systems` | Missões, níveis, conquistas |
| `guias/sistemas/roblox-economy-balancing` | Preços, recompensas, inflação de moeda |
| `guias/sistemas/roblox-simulator-economy` | Simulator, tycoon e idle: curva de upgrade, rebirth, números grandes, chance de ovos |
| `guias/sistemas/roblox-characters-animation` | Humanoid, dano, respawn, animações, tweens, ferramentas |
| `guias/sistemas/roblox-npc-ai` | Inimigos, pets que seguem, pathfinding |
| `guias/sistemas/roblox-physics` | Raycast, colisão, veículos, projéteis |
| `guias/sistemas/roblox-input` | Controles de teclado, toque, controle, câmera |
| `guias/sistemas/roblox-monetization` | Game pass, produtos, assinaturas, anúncios |
| `guias/sistemas/roblox-analytics-liveops` | Métricas, testes A/B, eventos, recompensas diárias |
| `guias/sistemas/roblox-teleport-matchmaking` | Lobby, partidas, vários lugares, grupos |
| `guias/sistemas/roblox-text-chat` | Chat, comandos, filtro de texto obrigatório |
| `guias/sistemas/roblox-world-building` | Mapas, terreno, iluminação por código, destruição |

### Level design (mapas e fases)
| Guia | Use quando |
|---|---|
| `guias/design/roblox-world-level-design` | Mundos, hubs, zonas, spawns, obbies, arenas, fluxo do jogador no Roblox |
| `guias/design/level-design` | Métricas do jogador, portões de habilidade sem travar o jogo, ritmo da fase |

### VFX
| Guia | Use quando |
|---|---|
| `guias/vfx/roblox-animation-vfx` | Partículas, beams, trails, highlights, efeitos ligados a animação |
| `guias/vfx/roblox-lighting` | Iluminação, atmosfera, pós-processamento, clima visual |
| `guias/blender/blender-weather-fx` e `guias/blender/blender-simulation` | Efeitos feitos no Blender (chuva, neve, fumaça, tecido) |

### SFX e música
| Guia | Use quando |
|---|---|
| `guias/sfx/roblox-audio` | Sons e música no Roblox: Audio API, 3D, volume, sons que não tocam |
| `guias/sfx/audio-design` | Técnica: mixagem, volume em dB, música que reage ao combate, passos variados |

### UI (interface)
| Guia | Use quando |
|---|---|
| `guias/ui/roblox-ui` | HUD, menus, lojas responsivos, celular, controle, safe area |
| `guias/ui/momentum-ui-style` | Deixar a UI bonita e com "cara de jogo da página inicial": estilo, juice, anti-genérico |
| `guias/ui/immersive-ui` | Menus que flutuam em 3D e inclinam com o mouse |

### UX (experiência)
| Guia | Use quando |
|---|---|
| `guias/ux/roblox-game-ux` | Primeiros 30 segundos, onboarding, fluxo da primeira sessão |
| `guias/ux/game-ui-ux` | Hierarquia, fluxo de menus, acessibilidade, legibilidade |
| `guias/ux/game-feel` | "Juice": impacto, screen shake, hit stop, resposta ao toque |
| `guias/ux/roblox-player-psychology` | Motivação, recompensa, por que o jogador fica ou sai |

### Blender (modelos 3D)
Comece sempre por `guias/blender/blender-core/GUIDE.md`: ele roda o código no Blender e
manda para o guia certo. Precisa do Blender 5.2 ou mais novo.

| Guia | Use quando |
|---|---|
| `blender-scene-setup` | Unidades, nomes, coleções |
| `blender-hardsurface-modeling` | Armas, máquinas, objetos duros (bevel, boolean) |
| `blender-sculpting` | Formas orgânicas, criaturas |
| `blender-retopology-uv` | Retopologia, UV, densidade de textura |
| `blender-pbr-materials`, `blender-texturing`, `blender-texture-baking` | Materiais, desgaste, bake de normal/AO |
| `blender-character-rigging`, `blender-facial-shapekeys` | Rig, pesos, rosto |
| `blender-animation` | Animações, loop, root motion |
| `blender-clothing`, `blender-hair-grooming` | Roupas e cabelo |
| `blender-stylized-npr` | Visual toon/anime |
| `blender-environment-kits`, `blender-geometry-nodes` | Cenários, kits modulares, procedural |
| `blender-game-optimization` | Limite de polígonos, LOD, draw calls |
| `blender-export-pipelines` | Exportar para o Roblox (veja `references/roblox.md` dentro dele) |
| `blender-asset-qa` | Conferir o modelo antes de exportar |
| `blender-lighting-lookdev`, `blender-rendering`, `blender-time-of-day` | Luz, render, thumbnails |
| `blender-video-editing`, `blender-pipeline-automation`, `blender-addon-development`, `blender-workflow-recipes` | Vídeo, automação, addons, receitas prontas |

Todo guia de Blender fica em `guias/blender/<nome>/GUIDE.md`.

## Combinações comuns

- **Jogo novo do zero:** `planos/planejar-jogo` → guia do gênero → `design/roblox-game-ideas` →
  `codigo/roblox-architecture`.
- **Arma ou habilidade com efeito e som:** `sistemas/roblox-combat-systems` +
  `vfx/roblox-animation-vfx` + `sfx/roblox-audio` + `codigo/roblox-security`.
- **Modelo do Blender para o Roblox:** `blender/blender-core` → guia de modelagem →
  `blender/blender-game-optimization` → `blender/blender-export-pipelines`.
- **Loja ou HUD:** `ui/roblox-ui` + `ui/momentum-ui-style` + `ux/game-ui-ux` +
  `sistemas/roblox-monetization`.
- **Salvar progresso:** `codigo/roblox-data-stores` + `codigo/roblox-security`.
- **Jogo travando:** `codigo/roblox-performance` (e `blender/blender-game-optimization` se
  forem modelos pesados).
- **Revisar antes de publicar:** `codigo/roblox-code-review` + `codigo/roblox-security` +
  `codigo/roblox-testing`.
