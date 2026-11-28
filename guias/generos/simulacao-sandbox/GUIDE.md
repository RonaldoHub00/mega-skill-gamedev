---
name: simulacao-sandbox
description: Simulação e sandbox no Roblox (simulator, tycoon, vida, fazenda, construção livre). Loop, pilares, MVP e armadilhas. Use ao planejar ou construir jogos de progresso por upgrade ou de criar e construir.
---

# Simulação e sandbox

## Loop
- **Simulator / tycoon:** fazer a ação → ganhar moeda → comprar upgrade → fazer a ação maior
  → rebirth (recomeçar com bônus).
- **Sandbox / construção:** juntar recursos ou itens → construir → mostrar para os outros →
  desbloquear peças novas.

## Pilares
- **Ação satisfatória.** O clique, a coleta ou a construção têm som, efeito e número subindo.
- **Curva de progresso.** Upgrades que dobram o ganho em tempos previsíveis (veja
  `sistemas/roblox-simulator-economy`).
- **Expressão.** O jogador deixa sua marca: base, decoração, pets, cosméticos.
- **Persistência.** Tudo que ele construiu continua lá amanhã.

## Cuidados no Roblox
- Não dá para salvar peças direto no DataStore: transforme a construção em dados (tipo,
  posição, rotação, cor) e confira o limite de tamanho (`codigo/roblox-data-stores`).
- Lote (plot) por jogador: o servidor confere se a peça está dentro do lote dele, na grade, e
  se ele pode pagar (`codigo/roblox-security`).
- Limite de peças por jogador para o servidor não travar (`codigo/roblox-performance`).
- Números grandes: formate (1.2K, 3.4M) e use contas que não estouram.
- Moeda e upgrade só mudam no servidor.

## MVP
- Simulator: 1 ação, 1 moeda, 5 upgrades, 1 área nova, rebirth, progresso salvo.
- Sandbox: 1 lote, 10 peças para construir, salvar e carregar, visitar o lote de outro.

## Armadilhas
- Tentar salvar `Instance` no DataStore.
- Cliente coloca peça em qualquer lugar ou de graça.
- Inflação: a moeda perde valor e os upgrades ficam sem graça.
- Milhares de peças sem limite (lag para todo mundo).

## Guias
`generos/roblox-genre-patterns` (simulator, tycoon, pets) · `sistemas/roblox-simulator-economy` ·
`sistemas/roblox-economy-balancing` · `sistemas/roblox-game-systems` ·
`codigo/roblox-data-stores` · `ui/momentum-ui-style` · `design/roblox-retention-monetization`
