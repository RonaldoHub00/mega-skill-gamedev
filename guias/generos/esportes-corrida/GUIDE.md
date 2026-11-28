---
name: esportes-corrida
description: Jogos de esporte (futebol, basquete, etc.) e de corrida no Roblox. Loop, pilares, MVP e armadilhas. Use ao planejar ou construir partidas esportivas, veículos, pistas e ranking de tempo.
---

# Esportes e corrida

## Loop
Partida ou corrida → placar ou tempo → recompensa → upgrade ou cosmético → próxima partida.

## Pilares
- **Física com sensação boa.** Bola e carro respondem bem e de forma previsível.
- **Justiça.** Ninguém ganha por lag ou por exploit.
- **Sessões curtas.** Partidas de 3 a 8 minutos e corridas de 1 a 3 minutos.
- **Ranking.** Melhor tempo, vitórias e temporadas dão motivo para repetir.

## Cuidados no Roblox
- **Dono da física (network ownership).** Bola do servidor é justa, mas atrasa. Bola de quem
  está perto responde rápido, mas dá para trapacear. Escolha de propósito e evite trocar o
  dono toda hora (`sistemas/roblox-physics`).
- Carros com constraints, não BodyMovers antigos (`sistemas/roblox-physics`, veículos).
- Tempo de volta calculado no servidor: confira os checkpoints na ordem e um tempo mínimo
  possível (`codigo/roblox-security`).
- Ranking com OrderedDataStore (`codigo/roblox-data-stores`).
- Controles de toque para direção e chute ou arremesso (`sistemas/roblox-input`).

## MVP
- Esporte: 1 quadra ou campo, 1 mecânica (chutar, arremessar), placar, tempo de partida, 2 times.
- Corrida: 1 pista, 1 carro, checkpoints, cronômetro, ranking de melhor tempo.

## Armadilhas
- Bola tremendo porque o dono troca entre jogadores.
- Cliente manda o próprio tempo de volta.
- Carro capotando o tempo todo (centro de massa e atrito).
- Partidas longas demais.

## Guias
`sistemas/roblox-physics` · `sistemas/roblox-input` · `codigo/roblox-data-stores` ·
`codigo/roblox-security` · `sistemas/roblox-game-systems` (rodadas e times) ·
`sistemas/roblox-teleport-matchmaking` · `ux/game-feel`
