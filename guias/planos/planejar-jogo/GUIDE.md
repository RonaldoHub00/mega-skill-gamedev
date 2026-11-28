---
name: planejar-jogo
description: Transformar uma ideia de jogo em plano de uma página, MVP jogável, lista de sistemas e marcos. Use antes de começar um jogo ou uma feature grande.
---

# Planejar um jogo

O objetivo é sair da conversa com um plano curto que dá para construir, e não com um
documento enorme que ninguém lê.

## Passo a passo

1. **Uma frase.** "É um jogo de ___ onde o jogador ___ para ___." Se não cabe numa frase,
   a ideia ainda está grande demais. Ajude a cortar.
2. **Gênero e público.** Escolha o guia de gênero no índice da skill e leia o loop dele.
   No Roblox, pense em celular e em sessões de 10 a 20 minutos.
3. **Loop principal em três tempos:**
   - 30 segundos: o que o jogador faz o tempo todo (pular, bater, coletar, atirar).
   - 5 minutos: o que esse ciclo libera (upgrade, área nova, item).
   - Sessão e semana: por que ele volta amanhã (progresso salvo, evento, amigos).
4. **Primeiros 30 segundos.** O jogador entra e já faz a ação principal, sem tutorial de
   texto. Veja `guias/ux/roblox-game-ux`.
5. **MVP (fatia vertical).** A menor versão jogável do começo ao fim de um loop: um mapa, uma
   arma ou ferramenta, um inimigo ou desafio, uma recompensa, salvar o progresso. Sem loja,
   sem eventos, sem 10 mapas.
6. **Lista de sistemas.** Para cada sistema do MVP, escreva quem é o dono (servidor ou
   cliente), que dados salva e qual guia usar (`codigo/` e `sistemas/`).
7. **Marcos.** Quebre em fatias que dá para testar sozinhas, cada uma terminando com algo
   jogável:
   - M1: protótipo cinza do loop de 30 segundos (dá para testar a diversão).
   - M2: MVP completo com progresso salvo.
   - M3: polimento (UI, VFX, SFX, game feel) e teste com 5 a 10 pessoas.
   - M4: monetização justa, analytics, publicar.
   - Depois: live ops (atualizações, eventos).
8. **Riscos.** Liste os 3 maiores (ex.: "combate pode não ser divertido no celular",
   "economia pode quebrar com troca"). Ataque o maior primeiro, no M1.

## Modelo de plano (1 página)

```markdown
# <Nome do jogo>
**Frase:** É um jogo de ___ onde o jogador ___ para ___.
**Gênero / público:** ___ / ___ (plataforma principal: celular)
**Loop:** 30 s: ___ · 5 min: ___ · volta amanhã porque: ___
**Primeiros 30 segundos:** ___
**Diferencial:** o que ninguém no Roblox faz igual: ___

## MVP
- [ ] ___
## Sistemas
| Sistema | Dono | Salva o quê | Guia |
|---|---|---|---|
## Marcos
- M1 (protótipo): ___
- M2 (MVP): ___
- M3 (polimento + teste): ___
- M4 (lançamento): ___
## Riscos
1. ___
## Fora do escopo (por enquanto)
- ___
```

## Regras

- Corte escopo sem dó. Uma coisa pronta e divertida vale mais que dez pela metade.
- Construa uma fatia jogável por vez, e teste cada uma antes da próxima.
- Teste com gente de verdade no M1 e no M3. Olhe onde travam e onde saem.
- Métricas para acompanhar depois do lançamento: retenção D1 e D7, tempo de sessão, onde o
  jogador sai na primeira sessão (veja `sistemas/roblox-analytics-liveops`).
- Monetização entra no M4 e nunca deve vender vitória (veja
  `design/roblox-retention-monetization`).

## Guias relacionados

- GDD completo e docs de sistemas: `guias/planos/game-docs`
- Testar a diversão em poucas horas: `guias/planos/prototype-fast`
- Caminho completo até live ops: `guias/planos/roblox-game-development-lifecycle`
- Gerar e comparar ideias: `guias/design/roblox-game-ideas`
