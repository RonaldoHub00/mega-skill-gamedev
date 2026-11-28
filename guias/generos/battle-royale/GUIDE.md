---
name: battle-royale
description: Battle royale no Roblox (muitos jogadores, loot, zona que fecha, último vivo vence). Loop, pilares, MVP e armadilhas. Use junto com fps-shooter ao planejar ou construir um battle royale.
---

# Battle royale

## Loop
Cair no mapa → pegar loot → lutar → a zona fecha → último vivo (ou time) vence → recompensa
e progresso → nova partida rápido.

## Pilares
- **Loot bem espalhado.** Todo canto tem algo útil, e os lugares melhores são mais perigosos.
- **Zona com ritmo.** Fases que apertam aos poucos e empurram os jogadores para o combate.
- **Voltar rápido.** Morreu? Assistir um pouco e voltar para a fila em segundos.
- **Progresso fora da partida.** Nível, passe e cosméticos, para valer a pena mesmo perdendo.

## Cuidados no Roblox
- Lobby num lugar e partida em servidor reservado (`sistemas/roblox-teleport-matchmaking`).
  Leve os dados do jogador junto e devolva-o ao lobby no fim.
- Tamanho do servidor: comece com 16 a 30 jogadores e só aumente medindo a performance.
- Mapa grande: StreamingEnabled e cuidado com memória no celular (`codigo/roblox-performance`).
- Tiro e dano validados no servidor (`generos/fps-shooter`, `codigo/roblox-security`).
- Dano da zona calculado no servidor. Confira movimento (teleporte e velocidade) contra exploit.
- Inventário e loot no celular: botões grandes e pegar com um toque.

## MVP
Mapa pequeno, 16 a 20 jogadores, 3 armas, 1 item de cura, zona com 3 fases, tela de vencedor,
volta ao lobby.

## Armadilhas
- Partida que nunca começa porque falta gente (use mínimo menor ou bots).
- Mapa pesado demais para celular.
- Loot gerado no cliente (exploiters criam itens).
- Ninguém se encontra no mapa: o mapa está grande demais para o número de jogadores.

## Guias
`generos/fps-shooter` · `sistemas/roblox-teleport-matchmaking` · `codigo/roblox-security` ·
`codigo/roblox-performance` · `sistemas/roblox-game-systems` (inventário, rodadas) ·
`ui/roblox-ui` · `sistemas/roblox-analytics-liveops`
