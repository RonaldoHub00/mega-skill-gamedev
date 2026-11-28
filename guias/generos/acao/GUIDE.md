---
name: acao
description: Jogos de ação no Roblox (combate rápido, hack-and-slash, brawler, battlegrounds). Loop, pilares, MVP e armadilhas. Use ao planejar ou construir um jogo focado em reflexo e combate.
---

# Ação (combate rápido)

## Loop
Entrar na arena ou sala → lutar contra ondas ou chefe → ganhar recompensa → melhorar
personagem ou golpes → desafio maior.

## Pilares
- **Controle que responde na hora.** O golpe começa no mesmo frame do toque.
- **Inimigo legível.** Todo ataque forte tem aviso (brilho, pose, som) antes de bater.
- **Impacto.** Hit stop curto, knockback, partícula, som e tremida de câmera em cada acerto
  (veja `guias/ux/game-feel`).
- **Escolhas.** Golpe leve, golpe forte, esquiva com invencibilidade curta e combos simples.

## Cuidados no Roblox
- Toque a animação, o VFX e o som **no cliente na hora** para ficar responsivo. O **servidor
  decide o dano**: ele confere distância, cooldown e hitbox com consulta espacial
  (`GetPartBoundsInBox` ou shapecast), nunca com `Touched`.
- Cooldown e dano moram no servidor. O cliente só pede "usei o golpe X".
- Celular: botões grandes na tela para golpe, esquiva e habilidade (`sistemas/roblox-input`).
- Muitas partículas derrubam o FPS no celular: limite efeitos por golpe.

## MVP
1 personagem, 3 ações (leve, forte, esquiva), 2 tipos de inimigo, 1 chefe, 1 arena,
recompensa salva.

## Armadilhas
- Hitbox com `Touched` (falha e é fácil de explorar).
- Cliente mandando "dei 50 de dano" (exploit garantido).
- Prioridade de animação errada (o golpe não aparece por cima do andar).
- Chefe sem padrão aprendível, que parece injusto.

## Guias
`sistemas/roblox-combat-systems` · `sistemas/roblox-characters-animation` ·
`codigo/roblox-security` · `codigo/roblox-networking` · `vfx/roblox-animation-vfx` ·
`sfx/roblox-audio` · `ux/game-feel` · `sistemas/roblox-npc-ai`
