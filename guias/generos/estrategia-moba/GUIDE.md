---
name: estrategia-moba
description: Jogos de estratégia (tempo real ou turnos) e MOBA no Roblox. Loop, pilares, MVP e armadilhas. Use ao planejar ou construir jogos de planejamento, recursos, unidades, heróis e trabalho em equipe tático.
---

# Estratégia e MOBA

## Loop
- **Estratégia:** juntar recursos → construir → treinar unidades → atacar ou defender →
  vencer o objetivo.
- **MOBA:** farmar na lane → subir nível e comprar itens → lutar em equipe → pegar
  objetivos → destruir a base inimiga.

## Pilares
- **Informação clara.** Minimapa, névoa de guerra e barras de vida legíveis.
- **Contra-ataques.** Toda unidade ou herói tem algo que vence e algo que perde para ele
  (pedra-papel-tesoura).
- **Partida curta.** No Roblox, mire em 10 a 15 minutos.
- **Equilíbrio.** Números em tabela, conferidos com script antes de testar
  (`sistemas/roblox-economy-balancing`, `generos/rpg` para fórmulas de dano).

## Cuidados no Roblox
- O servidor simula as unidades. O cliente só pede "mover estas unidades para cá", e o
  servidor confere se elas são dele (`codigo/roblox-security`).
- Muitas unidades: use pathfinding com cache e pooling (`sistemas/roblox-npc-ai`, parte de
  escalar NPCs) e mande estado compacto pela rede (`codigo/roblox-networking`).
- Câmera de cima e seleção por toque no celular (`sistemas/roblox-input`).
- Lobby + partida em servidor reservado (`sistemas/roblox-teleport-matchmaking`).

## MVP
- Estratégia: 1 mapa, 1 recurso, 3 unidades com contra-ataques, 1 condição de vitória.
- MOBA: 2v2 ou 3v3, 1 lane, 3 heróis com 2 habilidades cada, torres e base.

## Armadilhas
- Centenas de unidades com física própria (lag no servidor).
- Partidas longas demais para o público do Roblox.
- Um herói ou unidade forte demais que todo mundo escolhe.
- Esperar o lobby lotar: complete com bots ou aceite partidas menores.

## Guias
`generos/tower-defense` · `sistemas/roblox-npc-ai` · `codigo/roblox-networking` ·
`codigo/roblox-performance` · `sistemas/roblox-teleport-matchmaking` ·
`ui/roblox-ui` (HUD com muita informação) · `ux/game-ui-ux`
