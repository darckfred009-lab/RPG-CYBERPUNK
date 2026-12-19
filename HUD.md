---
status: rascunho
tags:
  - chromehaven
  - ui
  - hud
atualizado: 2026-12-14
---

# HUD

> **Regra:** o HUD só mostra o que muda uma **decisão**. Tudo o resto desaparece.

Linguagem visual: ver [[Menu Principal#6. Linguagem visual (design system)]].

---

## Layout (1280 × 720)

```
┌────────────────────────────────────────────────────────────────┐
│ ┌──────────────────┐          ·  N  ·             Chrome 1 240│
│ │ CONTRATO         │        ───┼───               ▮▮▮▮▯▯      │
│ │ Entrega no N4    │           │                               │
│ │ 08:42  ◆ risco   │      (bússola fina)                       │
│ └──────────────────┘                                           │
│                                                                │
│                                                                │
│                        ░░░  mundo  ░░░                         │
│                                                                │
│                                          ┌───────────────┐     │
│                                          │ Nome · Nv 12  │     │
│                                          │ ▬▬▬▬▬▬░░░ HP  │     │
│                                          │ ▬▬▬░░ postura │     │
│                                          └───────────────┘     │
│                                                                │
│  ▬▬▬▬▬▬▬▬▬▬  HP 82/100        [E] Interagir                    │
│  ▬▬▬▬▬▬░░░░  Stamina         ┌──┐ ┌──┐ ┌──┐ ┌──┐               │
│  ◈◈◈◈◇◇  Chrome 4            │ 1│ │ 2│ │ 3│ │ 4│               │
│  (cyberpsicose só se > 0)    └──┘ └──┘ └──┘ └──┘               │
└────────────────────────────────────────────────────────────────┘
```

---

## Elementos

### Canto inferior esquerdo — vitais

| Elemento | Tamanho | Comportamento |
|---|---|---|
| **Vida** | 220 × 6 px | Barra segmentada (10 blocos); branco-gelo → âmbar abaixo de 30% |
| **Stamina** | 220 × 3 px | Abaixo da vida; ciano; pisca 0,2 s quando falha uma ação |
| **Chrome** | 6 losangos + número | Âmbar; doses gastas apagam; regenera no hub |
| **Cyberpsicose** | 220 × 3 px | **Só aparece acima de 0%**; magenta; a 100% pulsa e mostra *SOBRECARGA* |
| **Estado** | ícones 16 × 16 | Sangramento, Ruído, Medo, EMP, Exposição (com tooltip) |

### Centro inferior — ações

| Elemento | Especificação |
|---|---|
| **Habilidades 1–2** | 44 × 44, ícone do estilo, tecla no canto, cooldown em sobreposição escura |
| **Implante ativo (3)** | 36 × 36, âmbar; desativado sem dose de Chrome |
| **Item (4)** | 36 × 36, contagem no canto |
| **Prompt de interação** | Texto centrado acima: `[E] Falar`, `[E] Arrombar (FOR 25)` |

> A barra de ações **desaparece fora de combate** (fade 0,25 s).

### Canto superior esquerdo — contrato

| Campo | Regra |
|---|---|
| **Nome do contrato** | 1 linha, truncado com "…" |
| **Objetivo atual** | 1 linha, atualiza a cada checkpoint |
| **Tempo** | `MM:SS`; âmbar a 30 s, magenta a 10 s (pulso lento) |
| **Risco** | Losango: comum cinza · perigoso âmbar · letal magenta |
| **Colapsar** | `H` esconde o cartão; fica só o losango + tempo |

### Canto superior direito — moeda

- `Chrome 1 240` em `RobotoMono`, âmbar.
- Ganhos/perdas mostram `+120` / `−80` a flutuar 1,2 s.

### Centro superior — bússola

- Fita de 360 px, ticks a cada 15°, letras N/E/S/O.
- Marcador de objetivo (losango ciano) e marcador de extração (quadrado).
- Desaparece quando há **barra de boss**.

### Inimigo — nameplate

Aparece apenas no **alvo em lock-on**, em **elites** e em **bosses**:

| Campo | Detalhe |
|---|---|
| **Nome + nível** | `Garra do 07 · Nv 9` |
| **Vida** | Barra fina 120 × 4 |
| **Postura** | Barra âmbar 120 × 2 por baixo (quebra = atordoa) |
| **Estados** | 3 ícones máx. |
| **Distância** | Mostrada só com a opção "HUD detalhado" |

### Boss

- Barra central 520 × 8, nome em caixa alta, **fases** como losangos por baixo.
- A bússola e o cartão de contrato escurecem para 40%.

### Feedback de combate

| Feedback | Spec |
|---|---|
| **Números de dano** | 14–20 px, brancos; crítico maior e ciano; dano recebido magenta. *Toggle nas definições* |
| **Direção do golpe** | Arco de 90° à volta do centro, 0,4 s; branco = bloqueável · vermelho = não bloqueável · magenta = Ruído |
| **Aparar** | Flash fino no centro + som seco; texto `APARADO` 0,5 s |
| **Postura quebrada** | `QUEBRA` no nameplate + 0,2 s de hit-stop |
| **Estado aplicado** | Ícone entra com escala 0,9 → 1 (0,12 s) |
| **Morte do alvo** | Nomeplate desvanece 0,3 s; sem explosão de partículas |

### Notificações (lado direito)

- **Loot:** até 3 cartões (item, raridade, quantidade), 4 s.
- **Reputação:** `+10 Garras do 07`, ciano.
- **Trait ativado:** texto pequeno no centro inferior (`Segunda Pele`), 1,5 s, uma vez por combate.
- **Objetivo:** `Novo objetivo: falar com Mara Vex`.

### Furtividade

- Ícone de olho junto à vida: **fechado** (escondido) · **meio** (suspeita) · **aberto** (detetado).
- Sem barra de "detenção" — só o ícone e o comportamento dos NPCs.

---

## Estados do HUD

| Estado | O que muda |
|---|---|
| **Exploração** | Fade para 25% após 3 s sem combate; só vida e Chrome ficam |
| **Combate** | Tudo visível; barra de ações ativa |
| **Boss** | Bússola/contrato escurecem; barra de boss entra |
| **Diálogo** | HUD esconde-se; fica só o prompt de escolha |
| **Cinemática** | HUD **totalmente desligado** |
| **Criação** | HUD desligado |
| **Morte** | Fade para preto; HUD desliga |

---

## Cores e tipografia

| Uso | Token |
|---|---|
| Vida | `#E8ECF2` (baixo: `#F0B24A`) |
| Stamina | `#5FD4E8` |
| Chrome | `#F0B24A` |
| Cyberpsicose | `#E85FA8` |
| Dano recebido | `#E85FA8` |
| Dano causado | `#E8ECF2` / crítico `#5FD4E8` |
| Texto | `Gotham` 14–16 · números `RobotoMono` |
| Labels | `GothamMedium` 10, caixa alta, tracking +1 |

---

## Mobile

```
┌──────────────────────────────┐
│ ▬▬▬▬▬  HP        Chrome ◈◈◇ │
│ ▬▬▬░░  Stamina              │
│                              │
│            mundo             │
│                              │
│                 ┌──┐         │
│        ┌──┐     │2 │         │
│        │1 │     └──┘         │
│        └──┘   (polegar direito)│
└──────────────────────────────┘
```

- Vida/stamina no **canto superior esquerdo** (polegar não tapa).
- Habilidades em **arco** no canto inferior direito (44–56 px).
- Contrato colapsa para **ícone + tempo**; tocar expande.
- Chrome no topo direito.
- Sem bússola em ecrãs < 6".

---

## Acessibilidade

- **Daltónicos:** telégrafos também por **forma** (círculo = bloqueável, triângulo = não bloqueável, losango = Ruído).
- **Reduzir movimento:** sem shake de câmara, sem pulso de baixa vida, sem parallax.
- **Escala do HUD:** 80–130%.
- **Números de dano:** on/off.
- **Barra de stamina:** on/off (para quem prefere ler o corpo).
- **Legendas:** falas de NPC e avisos de combate.

---

## Notas de implementação

- `ScreenGui` com `ResetOnSpawn = false`, `IgnoreGuiInset = true`.
- `UIScale` base 1280 × 720; testar 16:9, 16:10 e 21:9.
- Vida/stamina vêm do servidor; **nunca** calcular dano no cliente para exibição.
- Números de dano por `BillboardGui` (pool de 30, reciclado).
- HUD desliga-se com um único `Enabled = false` (cinemáticas/diálogo).
- Evitar `RunService.RenderStepped` para animar barras: usar `TweenService` em mudanças de valor.

---

## Referências visuais

> [!abstract] Moodboard completo, fontes e o que **evitar**: [[Referências Visuais]].

**09 · HUD em jogo + painel de contexto — The Ascent**
![[ref-09-hud-contexto.jpg|720]]
*O HUD vive nos cantos (minimapa em cima à direita, vida/arma em baixo à direita, objetivo em cima à esquerda); o centro é 100% mundo. O painel de escolha é um cartão retangular opaco com um único foco, sem retratos — o mesmo modelo para caixas de diálogo.*

**10 · Banner de missão — The Ascent**
![[ref-10-hud-objetivo.jpg|720]]
*Etiqueta pequena + nome em caixa alta + objetivo em texto fino, minimapa discreto. É o nível de ruído certo para o cartão de contrato.*

**11 · Conceito de HUD — Shoaib Khan**
![[ref-11-hud-conceito.jpg|620]]
*Molduras só nos cantos e traços de 1 px: presença sem desenhar caixas por todo o lado. Aplicar aos cantos da barra de vida e ao cartão de contrato; não copiar o vermelho.*

**12 · Aviso de contexto — Cyberpunk 2077**
![[ref-12-hud-aviso.jpg|620]]
*Cartão pequeno com cabeçalho em caixa alta e uma linha de detalhe; aparece sobre o mundo sem parar a ação. Modelo para avisos de contrato, loot raro e "Segunda Pele".*

---

## Ligações

- [[Menu Principal]] · [[Inventário e Habilidades]] · [[Criação de Personagem (UI)]] · [[Referências Visuais]]
- [[Mecânicas de Combate]] · [[Estilos de Luta]] · [[Armas]]
- [[Traits]] · [[Cyberpsicose]]

---

## Decisões por fechar

- [ ] Números de dano ligados por defeito ou desligados (visual mais "sério")?
- [ ] Bússola sempre visível ou só com objetivo ativo?
- [ ] Mostrar a **postura** de todos os inimigos ou só de elites/boss?
- [ ] O cartão de contrato deve poder ser arrastado?
