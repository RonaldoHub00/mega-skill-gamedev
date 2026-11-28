---
name: aventura
description: Jogos de aventura no Roblox (exploração, enigmas, história). Loop, pilares, MVP e armadilhas. Use ao planejar ou construir um jogo focado em explorar e resolver em vez de reflexo.
---

# Aventura (exploração, enigmas, história)

## Loop
Explorar → achar pista, item ou personagem → resolver enigma → abrir área nova ou parte da
história → explorar de novo.

## Pilares
- **Mundo que guia sozinho.** Luz, cor e pontos de referência mostram o caminho, sem setas
  o tempo todo (`vfx/roblox-lighting`).
- **Portões claros.** Uma porta trancada precisa de uma chave ou habilidade que o jogador
  entende (pular mais alto, lanterna, gancho).
- **História no cenário.** Bilhetes, objetos e lugares contam a história. Diálogo curto.
- **Ritmo.** Alterne exploração calma, enigma e um momento de tensão.

## Cuidados no Roblox
- Mapa grande: use StreamingEnabled e escreva código do cliente que aguenta peças que ainda
  não carregaram (`codigo/roblox-architecture`).
- Salve o progresso por checkpoint e por itens-chave (`codigo/roblox-data-stores`).
- Em grupo: o estado do enigma mora no servidor. Defina se todos precisam ajudar ou se um
  só resolve para todos.
- ProximityPrompt pode ser ativado por exploiter de longe: confira a distância no servidor
  (`codigo/roblox-security`).
- Cena com câmera: teste no celular e deixe pular.

## MVP
1 área, 3 enigmas, 1 portão de habilidade, 1 momento de história, progresso salvo.

## Armadilhas
- Jogador perdido sem saber para onde ir.
- Enigma que só um jogador do servidor consegue fazer, e os outros ficam parados.
- Texto longo demais (ninguém lê no celular).
- Peça do mapa `nil` no cliente por causa do streaming.

## Guias
`generos/puzzle` · `generos/visual-novel` (diálogo) · `sistemas/roblox-quest-progression-systems` ·
`sistemas/roblox-world-building` · `vfx/roblox-lighting` · `ux/roblox-game-ux` ·
`sfx/audio-design` (clima sonoro)
