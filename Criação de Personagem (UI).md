---
status: rascunho
tags:
  - chromehaven
  - ui
  - criacao
atualizado: 2026-12-14
---

# Criação de Personagem (UI)

> **Regra:** a criação é uma **cena do jogo**, não um editor. O jogador vê o personagem na cidade, à chuva, e a única coisa que faz é **girar** e **confirmar**.

Linguagem visual: ver [[Menu Principal#6. Linguagem visual (design system)]].

---

## Cena de fundo

| Elemento | Especificação |
|---|---|
| **Câmara** | Fixa, **17 studs** de distância, **FOV 40**, ligeiro drift de ±0,3 stud |
| **Personagem** | Ao centro-esquerda, em cima da plataforma, virado para a câmara |
| **Fundo** | Setor 07 à noite: torres, janelas, chuva, letreiro `CHROMEHAVEN` |
| **Luz** | Contraluz ciano + rim magenta; sem luz frontal dura (a cara PNG aguenta) |
| **Chuva** | Partículas contínuas; som de chuva + drone baixo |
| **UI** | Painel à direita (420 px) + rail de passos à esquerda (220 px) |

> O personagem é **real**: usa o mesmo `FaceBuilder` do jogo, por isso a cara, a piscada e as cores são exatamente as que vais ver no hub.

---

## Ecrã 0 — Nome e Género

Modal centrado, sobre a cidade desfocada (blur 8 px):

```
┌──────────────────────────────────────────┐
│  ATRIBUIÇÃO                              │
│                                          │
│  INSERIR NOME                            │
│  [ Kade____________________ ]  3–16      │
│                                          │
│  ESCOLHE O TEU GÉNERO                    │
│  ┌──────────────┐  ┌──────────────┐      │
│  │  MASCULINO   │  │  FEMININO    │      │
│  │   ▮ tronco   │  │   ▯ tronco   │      │
│  └──────────────┘  └──────────────┘      │
│                                          │
│                  [ CONTINUAR ]           │
└──────────────────────────────────────────┘
```

| Elemento | Regra |
|---|---|
| **Nome** | 3–16 caracteres; filtro do Roblox; feedback imediato ("Nome indisponível" se falhar) |
| **Género** | Dois cartões selecionáveis (não radio buttons pequenos); ícone de tronco |
| **CONTINUAR** | Desativado até nome válido + género escolhido |
| **Cancelar** | Volta ao título (ESC) |

> O género define **tronco** e **pool de olhos** — a UI diz isso numa linha discreta por baixo dos cartões.

---

## Ecrã 1 — Criação (layout)

```
┌───────────────────────────────────────────────────────────────┐
│ NOVA ATRIBUIÇÃO                                    Chrome: —  │
│                                                               │
│ ① APARÊNCIA   │                                   ┌─────────┐ │
│ ② RAÇA        │            (personagem)           │ PAINEL  │ │
│ ③ TRAITS      │                                   │ ATIVO   │ │
│ ④ ESTILO      │                                   │         │ │
│ ⑤ RESUMO      │                                   └─────────┘ │
│                                                               │
│ KADE · FEMININO                                    [ATRIBUIR] │
└───────────────────────────────────────────────────────────────┘
```

- **Rail de passos:** ① a ⑤, clicáveis; um passo concluído ganha um traço ciano.
- **O avatar é automático** (R6 + avatar Roblox): não ocupa passo. O passo ① já mostra a cara e a paleta racial aplicadas.
- **Painel ativo:** 420 px, fundo `#11151C` 85%, borda 1 px.
- **ATRIBUIR:** sempre visível, mas só ativo quando tudo tem valor (nome, género, raça, 3 traits, estilo).
- **Custo:** no CUSTOMIZE mostra **"Grátis"**; no hub mostra o custo em Chrome.

---

## Passo ① — Aparência

```
┌─────────────────────────────────────┐
│ APARÊNCIA                           │
│                                     │
│  OLHOS        Afiado                │
│  SOBRANCELHAS Arqueada              │
│  NARIZ        V                     │
│  BOCA         Sorriso torto         │
│  EXTRA        Circuito              │
│  ÍRIS         ● #6FD3E8             │
│  PELE         ● #C68F69             │
│  CABELO       ● #1B1E24             │
│                                     │
│         [   GIRAR   ]               │
│   cada elemento é sorteado          │
│   separadamente                     │
└─────────────────────────────────────┘
```

- **Sem escolha por peça.** Os chips são **informativos**, não botões.
- **GIRAR** re-sorteia tudo (olhos do pool do género, sobrancelhas, nariz, boca, extra, íris, pele, cabelo).
- **Sem pity** e **sem histórico** para aparência (é barata).
- No CUSTOMIZE é **grátis e ilimitado**.

> [!tip] A geometria de cada peça, as regras de tinta e o resultado de cada sorteio estão em [[Exemplos de Rosto]] (catálogo em números + referências Deepwoken / Devil Hunter).

---

## Passo ② — Raça

```
┌─────────────────────────────────────┐
│ RAÇA                    ÉPICO ●     │
│                                     │
│  HOLLOWED                           │
│  Oco · Ruído                        │
│                                     │
│  Pity  ▓▓▓▓▓▓░░░░░░░░  12/50        │
│                                     │
│  Histórico:  Chrome-Blood · Raro    │
│              Humano · Comum         │
│              Synth-kin · Épico      │
│                                     │
│         [   GIRAR   ]               │
└─────────────────────────────────────┘
```

| Regra | Detalhe |
|---|---|
| **Raridade** | Badge com cor + **texto** (acessibilidade daltónica) |
| **Pity** | Barra **12/50**; enche a cada giro sem Lendário |
| **Histórico** | Últimas 3 tiragens, só leitura |
| **Reveal** | 0,8 s: scanline + flash na cor da raridade + nome a entrar |
| **Bloqueio** | Botão desativado durante o pedido ao servidor (spinner fino) |
| **Pele** | Ao trocar de raça, a UI avisa: *"A pele foi re-sorteada para a gama Hollowed."* |

---

## Passo ③ — Traits

```
┌─────────────────────────────────────┐
│ TRAITS                              │
│                                     │
│  I    RARO    Carniceiro            │
│       +18% dano contra a sangrar    │
│       Pity 03/30     [ GIRAR I ]    │
│                                     │
│  II   COMUM   Pé Leve               │
│       +8% velocidade                │
│       Pity 11/30     [ GIRAR II ]   │
│                                     │
│  III  ÉPICO   Segunda Pele          │
│       1×/descanso sobrevives a 15%  │
│       Pity 00/30     [ GIRAR III ]  │
└─────────────────────────────────────┘
```

- **Três botões independentes.** Girar a II **não bloqueia** nem altera a I ou a III (pedidos separados).
- Cada slot tem **pity próprio (30)** e **histórico próprio (3)** — mostrado como 3 pontos com tooltip.
- **Duplicados:** se o servidor devolver um trait já presente noutro slot, re-sorteia sozinho e a UI mostra *"já tinhas — a cidade tentou outra vez"*.
- O texto do efeito é **uma frase** (o resto vai no detalhe ao hover/segurar).

---

## Passo ④ — Estilo Inicial

```
┌─────────────────────────────────────┐
│ ESTILO INICIAL                      │
│                                     │
│  ┌─────────┐ ┌─────────┐ ┌────────┐ │
│  │ BRUTO   │ │ LÂMINA  │ │ LANÇA  │ │
│  │ FOR     │ │ DES     │ │ FOR+DES│ │
│  │ marreta │ │ faca    │ │ lança  │ │
│  └─────────┘ └─────────┘ └────────┘ │
│  ┌─────────┐ ┌─────────┐            │
│  │ GATILHO │ │ TÉCNICO │            │
│  │ DES     │ │ CIB     │            │
│  │ pistola │ │ drone   │            │
│  └─────────┘ └─────────┘            │
│                                     │
│  ⚠ Pureblood: Técnico/smart-link    │
│    vão render menos.                │
└─────────────────────────────────────┘
```

- Cartões de 160 × 96; selecionado = borda ciano + fundo 5% mais claro.
- Mostra **atributo**, **arma inicial** e **fantasia** em uma linha.
- Aviso contextual para **Pureblood** (CIB baixa / sem smart-link).
- Pode ser mudado antes do ATRIBUIR sem custo.

---

## Passo ⑤ — Resumo

```
┌─────────────────────────────────────┐
│ RESUMO                              │
│                                     │
│  NOME      Kade                     │
│  GÉNERO    Feminino                 │
│  RAÇA      Hollowed · Épico         │
│  OLHOS     Afiado · Nariz V         │
│  TRAITS    Carniceiro · Pé Leve ·   │
│            Segunda Pele             │
│  ESTILO    Lâmina · Faca de combate │
│  FOR 8 · DES 13 · VIG 8 · CIB 13    │
│  VON 18 · PRE 8                     │
│  Tolerância 75% · Reputação -20     │
│                                     │
│         [   ATRIBUIR   ]            │
└─────────────────────────────────────┘
```

- Tudo em **texto** (nada de ícones coloridos).
- **ATRIBUIR** abre o modal de confirmação.

---

## Modal de confirmação

```
┌──────────────────────────────────────┐
│  CONFIRMAR ATRIBUIÇÃO?               │
│                                      │
│  Depois de entrares na cidade,       │
│  voltar a girar custa Chrome.        │
│                                      │
│         [ CANCELAR ]  [ CONFIRMAR ]  │
└──────────────────────────────────────┘
```

- **Confirmar** = hold 0,8 s no botão (evita cliques acidentais).
- Depois → grava no servidor → **cinemática obrigatória**.

---

## Cinemática de confirmação (obrigatória)

**Duração alvo: 8–10 s. Não é skippable. ESC desativado. Tem de ser melhorada.**

| Tempo | O que acontece |
|---|---|
| 0,0–1,5 s | A câmara aproxima-se; a chuva abafa; som de servo |
| 1,5–3,5 s | A placa da cara "liga": íris acende, olhos abrem, primeira piscada |
| 3,5–5,5 s | Glitch magenta/ciano; linhas de registo correm no ecrã |
| 5,5–7,0 s | Carimbo: **REGISTO PROVISÓRIO · Nº 07-XXXX** |
| 7,0–8,5 s | Fade para preto; texto: **SETOR 07 — A BOCA** |
| 8,5–10 s | Ecrã do hub carrega |

- **Reduzir movimento** (acessibilidade) encurta os movimentos de câmara, **não** salta a cena.
- A UI de criação **desaparece** por completo durante a cena.

---

## Giros em jogo (Posto do Registo)

Mesmo layout, com diferenças:

| Elemento | Mudança |
|---|---|
| **Custo** | Mostrado em Chrome no botão (ex.: `GIRAR · 250`) |
| **Confirmar** | Modal antes de gastar (hold 0,8 s) |
| **Bloqueio** | Durante contrato ativo: painel abre em modo leitura com aviso |
| **Pity/histórico** | Iguais aos do CUSTOMIZE |
| **Fecho** | Volta ao terminal do hub |

---

## Comportamento e erros

| Situação | UI |
|---|---|
| Pedido ao servidor | Botão desativado + linha de loading (0,35 s mín.) |
| Erro de rede | Toast: *"O Registo não respondeu. Tenta outra vez."* |
| Nome filtrado | Texto vermelho por baixo do campo; CONTINUAR desativado |
| Tentar girar em contrato | Botão cinza + tooltip *"Termina o contrato primeiro."* |
| Personagem já existe | CUSTOMIZE avisa do custo antes de abrir |

---

## Mobile

- Rail de passos → **tabs horizontais** no topo do *bottom sheet*.
- Painel → **bottom sheet** com 60% da altura; personagem visível em cima.
- Botões ≥ **48 px**; texto mínimo 14 px; GIRAR ocupa a largura toda.
- Cartões de estilo em grelha 2 colunas.
- A câmara aproxima-se da cara no passo Aparência.

---

## Notas de implementação

- `ScreenGui` com `IgnoreGuiInset = true` e `ResetOnSpawn = false`.
- Tudo dentro de um `UIScale` (base 1280 × 720).
- Bloquear controlos do jogador durante a criação (`ContextActionService` ou `PlayerModule`).
- Câmara controlada no cliente; nunca no servidor.
- O preview usa o rig real + `FaceBuilder` (não uma imagem estática).
- Nenhum dado é previsto no cliente: raça, traits e pity vêm do servidor.
- `Confirm` só é enviado depois do hold de 0,8 s.

---

## Referências visuais

> [!abstract] Moodboard completo, fontes e o que **evitar**: [[Referências Visuais]].

**06 · Aparência — Cyberpunk 2077 ("Set V's Appearance", feminino)**
![[ref-06-aparencia-cp2077-f.jpg|620]]
*O rosto ocupa o ecrã; os controlos são uma coluna estreita à direita com o valor em destaque. As presets à esquerda mostram que uma lista de tiragens é legível sem miniaturas grandes. No Chromehaven os "sliders" são chips informativos + botão GIRAR.*

**07 · Criador de rosto — Cyberpunk 2077 (detalhe)**
![[ref-07-criador-rosto.jpg|620]]
*O retângulo magenta mostra **onde** a cara está a mudar sem sliders. É o modelo do passo ①: realçar o elemento sorteado (olhos, nariz, boca…) em vez de listar opções.*

**08 · Aparência — Cyberpunk 2077 ("Set V's Appearance")**
![[ref-08-aparencia-cp2077-m.jpg|620]]
*Ecrã limpo: fundo quase preto, um título em ciano, um foco. Sem HUD, sem moeda, sem distrações.*

---

## Ligações

- [[Criação de Personagem]] · [[Aparência (R6 + regras)]] · [[Exemplos de Rosto]]
- [[Menu Principal]] · [[HUD]] · [[Inventário e Habilidades]] · [[Referências Visuais]]
- [[Lista de Raça]] · [[Traits]] · [[Estilos de Luta]]

---

## Decisões por fechar

- [ ] A câmara mostra o personagem de corpo inteiro ou da cintura para cima?
- [ ] O painel fica à **direita** (como escrito) ou à esquerda?
- [ ] Mostrar os **pesos** das raças (40%…) ao jogador ou só a raridade?
- [ ] O histórico de giros mostra o **nome** ou só a raridade?
