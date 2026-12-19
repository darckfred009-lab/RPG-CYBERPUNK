---
status: rascunho
tags:
  - chromehaven
  - ui
  - inventario
  - habilidades
atualizado: 2026-12-14
---

# Inventário e Habilidades

> *"O que levas diz quem és. O que sabes diz quanto tempo te resta."*

Ecrã único, aberto com `Tab` (ou pelo menu de pausa), com dois separadores: **INVENTÁRIO** e **HABILIDADES**. Uma **rail de personagem** fica sempre visível à esquerda.

Linguagem visual: ver [[Menu Principal#6. Linguagem visual (design system)]].

---

## Layout

```
┌──────────────────────────────────────────────────────────────────┐
│  INVENTÁRIO   HABILIDADES                              ◈ 1 240   │
│                                                                  │
│ ┌──────────────┐  ┌────────────────────────────────────────────┐ │
│ │ KADE         │  │  CATEGORIAS                                │ │
│ │ Hollowed     │  │  Armas · Armadura · Mods · Implantes ·     │ │
│ │ Nv 12        │  │  Consumíveis · Disfarces · Mnes · Cofre    │ │
│ │              │  │                                            │ │
│ │ FOR 8  DES 13│  │  ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐       │ │
│ │ VIG 8  CIB 13│  │  │    │ │    │ │    │ │    │ │    │       │ │
│ │ VON 18 PRE 8 │  │  └────┘ └────┘ └────┘ └────┘ └────┘       │ │
│ │              │  │  ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐       │ │
│ │ Tolerância   │  │  │    │ │    │ │    │ │    │ │    │       │ │
│ │ 75%          │  │  └────┘ └────┘ └────┘ └────┘ └────┘       │ │
│ │              │  │                                            │ │
│ │ Reputação    │  │  ┌──────────────────────────────────────┐  │ │
│ │ Garras +40   │  │  │ DETALHE DO ITEM                     │  │ │
│ └──────────────┘  │  │ Faca de combate · Comum · Corte     │  │ │
│                   │  │ Dano 18 · Ritmo 1,7/s · Alcance 1,5 │  │ │
│                   │  │ [ EQUIPAR ]  [ MODIFICAR ]          │  │ │
│                   │  └──────────────────────────────────────┘  │ │
└──────────────────────────────────────────────────────────────────┘
```

---

## Rail de personagem (sempre visível)

| Campo | Nota |
|---|---|
| Nome + género | — |
| Raça + raridade | — |
| Nível | — |
| 6 atributos | Valores atuais (base + equipamento) |
| Tolerância a implantes | % e uso atual (ex.: 75% · 62/75) |
| Chrome | Saldo |
| Reputação | Facção com maior valor |

---

# 1. Inventário

## Categorias

| Categoria | Conteúdo | Limite |
|---|---|---|
| **Armas** | Armas de impacto, corte, fogo e tecnológicas | — |
| **Armadura** | Leve · média · pesada | — |
| **Mods** | Mira smart, fio serrado, contrapeso, silenciador, etc. | Empilháveis (até 10) |
| **Implantes** | Por zona (cabeça, olhos, braços, coluna, pele, pernas) | — |
| **Bio-enxertos** | Só Pureblood | — |
| **Consumíveis** | Kits médicos, doses de Chrome, antídotos | Pilhas de 5 |
| **Disfarces** | Luvas, lentes, maquilhagem, gola, camuflagem, máscara | — |
| **Mnes** | Memórias gravadas (comércio/coleção) | — |
| **Cofre de Traits** | 12 espaços | Fixo |

- **Capacidade:** 60 espaços (30 visíveis, scroll). Armas/armaduras ocupam 1; consumíveis empilham.
- **Filtros:** tipo, raridade, atributo, "só equipável", "só venda".
- **Pesquisa:** nome.
- **Favoritos:** cadeado impede venda/destruição.

## Slots equipados

| Slot | Quantidade |
|---|---|
| Arma principal | 1 |
| Secundária / escudo | 1 |
| Armadura | 1 |
| Implantes | 6 zonas + slots extra da raça |
| Disfarces | Cabeça · Rosto · Mãos · Corpo (4) |
| Consumível rápido | 1 (tecla 4) |

> **Chrome-Blood / Synth-kin / Humanos** têm slots extra de implante — aparecem como slots vazios com um "+" e a etiqueta *extra*.

## Detalhe do item

| Bloco | Conteúdo |
|---|---|
| **Cabeçalho** | Ícone, nome, raridade (cor + texto), tipo |
| **Stats** | Dano, ritmo, alcance, atributo, requisitos, mods |
| **Comparação** | Seta verde/vermelha contra o item equipado (dano, defesa, peso) |
| **Ações** | `EQUIPAR` · `MODIFICAR` · `GUARDAR` · `VENDER` (só no hub) · `DESTRUIR` (hold 1,5 s) |
| **Aviso** | Requisito não cumprido → botão cinza + "FOR 30 necessário" |

## Cofre de Traits

```
┌─────────────────────────────────────────────┐
│ TRAITS ATIVOS                               │
│  I   Raro     Carniceiro                    │
│  II  Comum    Pé Leve                       │
│  III Épico    Segunda Pele                  │
│                                             │
│ COFRE (7/12)                                │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐               │
│  │Raro│ │Com.│ │Épi.│ │Raro│  …             │
│  └────┘ └────┘ └────┘ └────┘               │
└─────────────────────────────────────────────┘
```

- Trocar um trait ativo por um do cofre: o ativo vai para o cofre, o escolhido entra.
- **Sem duplicados** — a UI bloqueia a troca se o trait já estiver noutro slot.
- Traits não podem ser vendidos (decisão em aberto).

## Disfarces (esconder marcas)

- Ao equipar, a rail mostra **"Marcas visíveis: 2/3"** e quais estão escondidas.
- **Maquilhagem de base** é consumível (duração 1 dia de jogo).
- **Camuflagem de pele** é rara (2 h); a UI mostra o tempo restante.
- **Máscara facial** esconde tudo, mas aplica **−PRE** (indicado no item).

## Mnes

- Cartão com memória: nome, origem, valor, facção interessada.
- **Hollowed:** cartão cinza, botão desativado, tooltip *"O teu corpo já não grava memórias."*
- Venda no mercado negro ou entrega a facções.

---

# 2. Habilidades

## Sub-separadores

`ATRIBUTOS` · `RAÇA` · `CLASSE` · `IMPLANTES & TRAITS`

### Atributos

| Coluna | Conteúdo |
|---|---|
| Atributo | FOR · DES · VIG · CIB · VON · PRE |
| Base | 10 + raça + pontos gastos |
| Equipamento | +X de armas/implantes |
| Total | Base + equipamento |
| Ação | `+` quando há pontos por gastar |

- **Derivados** em baixo: vida, stamina, capacidade de Chrome, limiar de cyberpsicose, carga.
- **Reespecializar:** botão na clínica (500 Chrome + 20/ponto; 1.º grátis até nível 10) — hold 0,8 s.

### Raça

```
┌──────────────────────────────────────────────┐
│ HOLLOWED · Épico            Pontos: 3        │
│ Oco · Ruído                                  │
│                                              │
│  RUÍDO           VAZIO           RETORNO     │
│  ○ Antena        ● Apagar        ○ Teimosia  │
│  ○ Sussurro      ○ Deslizar      ○ Último Fio│
│  ○ Grito Branco  ○ Sem Peso      ○ Eco Próprio│
│  ○ Coro          ○ Ninguém...    ○ Duas Vezes │
└──────────────────────────────────────────────┘
```

| Estado do nó | Visual |
|---|---|
| **Bloqueado** | Círculo escuro, linha `#2A3140` |
| **Disponível** | Contorno ciano, fundo 10% ciano |
| **Aprendido** | Preenchido ciano, ícone branco |
| **Sem pontos** | Contorno âmbar tracejado + "0 pontos" |
| **Requisito falhado** | Cinza + "VON 35" no tooltip |

- Detalhe do nó: nome, efeito (1 frase), custo (1 ponto), requisito, `APRENDER`.
- **Raça:** 12 pontos ao longo dos níveis 4–48.

### Classe

- Mostra o **estilo ativo** e a **Maestria 1–12** (barra de progresso: "Nível 5 · 2/3 contratos").
- **3 ramos × 4 nós** do estilo (Bruto, Lâmina, Lança, Gatilho, Técnico).
- **Pontos de Classe** = nível de maestria.
- Trocar de estilo: botão no instrutor (fora do ecrã) com custo; a UI avisa que a maestria fica guardada.

### Implantes & Traits

| Bloco | Conteúdo |
|---|---|
| **Implantes ativos** | Lista dos implantes equipados com habilidade: ícone, custo em Chrome, cooldown, `3` no HUD |
| **Traits ativos** | 3 cartões (I/II/III) com raridade, efeito e botão `ABRIR COFRE` |
| **Cofre** | 12 espaços; equipar/guardar |
| **Sinergias** | Avisos: "Este implante exige CIB 35" / "Acima da tolerância: +12% cyberpsicose" |

---

## Interação

| Ação | Atalho |
|---|---|
| Abrir/fechar | `Tab` (ou menu) |
| Fechar | `Esc` |
| Navegar | Rato / setas |
| Equipar | Duplo clique ou `E` |
| Comparar | Segurar `Shift` |
| Filtrar | `F` |
| Cofre | `T` |

- Durante um **contrato ativo**: inventário abre, mas **não se pode vender/destruir**; habilidades podem ser aprendidas se houver pontos.

---

## Mobile

- Duas colunas colapsam para uma: rail vira **cabeçalho** (nome, nível, Chrome).
- Grelha 4 × 5; detalhe do item em **bottom sheet**.
- Categorias em **scroll horizontal**.
- Árvores: zoom com pinça; nós ≥ 44 px.

---

## Notas de implementação

- Inventário e habilidades são **do servidor**; o cliente só desenha.
- Equipar/guardar/aprender → `RemoteFunction` com validação (requisitos, tolerância, duplicados).
- Atualizações por evento (`InventoryChanged`, `SkillsChanged`) — sem polling.
- Ícones: `ImageLabel` com `ScaleType = Fit`; atlas único para reduzir draw calls.
- Nunca confiar no cliente para calcular dano/atributos finais.

---

## Referências visuais

> [!abstract] Moodboard completo, fontes e o que **evitar**: [[Referências Visuais]].

**13 · Inventory UI Redesign (Witcher 3) — Laura Elek**
![[ref-13-inventario-witcher.jpg|720]]
*Quase o nosso layout: grelha de armas + grelha de armadura à esquerda, slots equipados ao centro, personagem em pose à direita, prompts de teclado no rodapé. No Chromehaven todas as células têm o mesmo tamanho (64 × 64).*

**14 · Inventário — Cyberpunk 2077**
![[ref-14-inventario-cp2077.jpg|620]]
*Personagem ao centro com os slots à volta organizados por zona — o modelo direto dos slots de implante por zona (cabeça, olhos, braços, coluna, pele, pernas). Stats em números grandes à esquerda.*

**15 · Mochila / grelha — Cyberpunk 2077**
![[ref-15-inventario-grelha.jpg|620]]
*Filtros por tipo, pesquisa e ordenação no cabeçalho. No Chromehaven a grelha é mais densa (6–8 colunas) porque há 60 espaços.*

**16 · Detalhe do item — Wilma Sköld (sci-fi item panel)**
![[ref-16-item-detalhe.jpg|620]]
*Nome + descrição curta + preço em número grande + atributos em pontos (●●●●○) + lista de melhorias com preço e botão. Modelo para o painel "DETALHE DO ITEM" e para os mods.*

**17 · Cyberware — Cyberpunk 2077**
![[ref-17-implantes-cp2077.jpg|620]]
*Mapa do corpo com linhas a ligar cada zona de implante ao seu nome. Referência para o sub-separador **Implantes & Traits** (e para o ecrã de implantes da v2).*

**18 · Perks / personagem — Cyberpunk 2077**
![[ref-18-arvore-perks.jpg|620]]
*Nível em número grande + descrição em bullets curtos: o tom do detalhe de nó das árvores de raça e classe. Não copiar o grafo em hexágonos — as nossas árvores são 3 ramos × 4 nós.*

---

## Ligações

- [[Menu Principal]] · [[HUD]] · [[Referências Visuais]]
- [[Armas]] · [[Estilos de Luta]] · [[Sistema de Implantes]] · [[Lista de Implantes]]
- [[Traits]] · [[Atributos]] · [[Aparência (R6 + regras)]]
- [[Como funcionam as Árvores]] · [[Árvore de cada Raça]] · [[Árvore de Classe de Luta]] · [[Árvore de Poder de Implantes]]

---

## Decisões por fechar

- [ ] Capacidade fixa de 60 ou expansível (comprável)?
- [ ] Traits podem ser **vendidos** ou só trocados no cofre?
- [ ] O ecrã mostra **peso** ou é só por slots?
- [ ] Atributos podem ser redistribuídos no ecrã ou só na clínica (como escrito)?
