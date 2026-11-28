---
name: momentum-ui-style
description: Regras de estilo para UI de Roblox com cara de jogo da página inicial. Use junto com roblox-ui quando a interface precisa ficar bonita, com movimento e sem visual genérico.
---

# Estilo de UI (momentumcash + Izzy)

Use com `guias/ui/roblox-ui` (que cuida de layout e responsividade). Estes arquivos cuidam
do visual e da sensação. Abra só o que o pedido precisa:

| Arquivo | Use quando |
|---|---|
| `izzy-design.md` | Hierarquia visual: o jogador entende o mais importante em 1 segundo |
| `izzy-style-presets.md` | Escolher uma direção de estilo (moderno, cartoon, simulator, terror...) |
| `izzy-responsive.md` | A UI tem que funcionar em celular, PC e console |
| `izzy-interaction-motion.md` | Estados de botão (hover, clique, desativado) e tempo das animações |
| `juice.md` | Bounce, partículas no clique, números que sobem, brilho |
| `style-craft.md` | Imagens, bordas, gradientes, contornos, PNG com fundo preto |
| `3d-menus.md` | Menus em 3D (veja também `guias/ui/immersive-ui`) |
| `izzy-anti-slop.md` | Revisar antes de entregar, para fugir do visual "feito por IA" |
| `izzy-debugging.md` | Consertar ou melhorar uma UI que já existe, sem refazer tudo |

Ordem sugerida para uma tela nova: `izzy-design` → `izzy-style-presets` → montar com
`roblox-ui` → `izzy-interaction-motion` + `juice` → `izzy-responsive` → `izzy-anti-slop`.

Alguns arquivos citam skills da Kitkopika (`roblox-ui-style-craft`, `roblox-ui-dynamic-juice`,
`roblox-ui-3d-stage`). Elas não vêm neste pacote. Ignore a citação se não estiverem instaladas.

Os kits prontos (HUD, loja, nametag, mercador) são arquivos `.rbxm` e não vêm aqui. Baixe
em github.com/momentumcash/momentums-ui-pack-v2 e github.com/momentumcash/3d-ui-pack.
