---
name: cozy
description: Jogos cozy no Roblox (relaxantes, sem punição: fazenda, decoração, pesca, café, coleção). Loop, pilares, MVP e armadilhas. Use ao planejar ou construir um jogo calmo focado em rotina, criatividade e convívio.
---

# Cozy (relaxante, sem punição)

## Loop
Pequenas tarefas do dia (plantar, pescar, cozinhar) → coletar → decorar ou expandir o
espaço → mostrar para amigos → voltar amanhã para ver o que cresceu.

## Pilares
- **Sem derrota.** Errar não tira nada importante do jogador.
- **No ritmo do jogador.** Metas pequenas e opcionais, nada de cronômetro apertando.
- **Expressão.** Decorar, combinar cores e colecionar.
- **Calma nos sentidos.** Cores suaves, sons macios, música baixa
  (`sfx/audio-design`: mixagem calma, sem picos).
- **Convívio.** Visitar o espaço dos amigos e ajudar.

## Cuidados no Roblox
- Coisas que crescem com o tempo: use o relógio do servidor (`os.time()` no servidor),
  nunca o do cliente, e calcule o progresso offline ao entrar.
- Casa ou lote salvo como dados, igual ao sandbox (`generos/simulacao-sandbox`).
- Visitas: lotes no mesmo servidor ou servidor reservado do dono
  (`sistemas/roblox-teleport-matchmaking`).
- Monetização gentil: cosméticos e decoração. Nada de pressão.

## MVP
1 atividade (ex.: 3 tipos de planta), 1 espaço pequeno com 10 itens de decoração,
crescimento com o tempo, progresso salvo.

## Armadilhas
- Grind disfarçado de cozy (tarefas repetitivas sem prazer).
- FOMO ("só hoje!") que vai contra a calma do gênero.
- Relógio do cliente manipulado para acelerar tudo.
- UI lotada de botões e avisos.

## Guias
`generos/simulacao-sandbox` · `sistemas/roblox-analytics-liveops` (eventos e recompensas
diárias) · `codigo/roblox-data-stores` · `ui/momentum-ui-style` · `ux/roblox-player-psychology` ·
`sfx/audio-design` · `vfx/roblox-lighting`
