---
status: rascunho
tags:
  - chromehaven
  - ui
atualizado: 2026-12-14
---

# Menu Principal

> *"O ecrã mais importante do jogo é aquele em que ainda não entraste."*

Há três menus, e todos falam a mesma língua:

1. **Ecrã de título** — CHROMEHAVEN + PLAY / CUSTOMIZE
2. **Pausa (ESC)** — Personagem, Inventário, Habilidades, Definições
3. **Terminal do hub** — contratos, giros, serviços do Setor 07

---

## 1. Ecrã de título

```
┌──────────────────────────────────────────────────────────────┐
│                                                    ⚙  ⓘ      │
│                                                              │
│      C H R O M E H A V E N                                   │
│      ─────────────────                                    │
│      SETOR 07 · NEON E CHROME                                │
│                                                              │
│      [ PLAY ]                                                │
│      [ CUSTOMIZE ]                                           │
│                                                              │
│                                             ░░ silhueta ░░   │
│  v0.1 · não publicado                       (personagem)     │
└──────────────────────────────────────────────────────────────┘
```

| Elemento | Especificação |
|---|---|
| **Fundo** | Cena 3D real (chuva, néon, torres), câmara em deriva lenta (~0,02 rad/s) |
| **Logo** | `CHROMEHAVEN` em caixa alta, tracking largo, branco-gelo com brilho magenta muito subtil |
| **Subtítulo** | `SETOR 07 · NEON E CHROME` — 14 px, cinza-azulado |
| **Botões** | Painel escuro, borda 1 px, texto caixa alta; hover = borda ciano + leve deslocação de 2 px |
| **Silhueta** | Personagem do jogador à direita, contraluz magenta/ciano, sem detalhe facial |
| **Rodapé** | Versão + estado do build (pequeno, canto inferior esquerdo) |
| **Canto superior direito** | ⚙ Definições · ⓘ Créditos |
| **Áudio** | Chuva + drone de sintetizador baixo; nenhum tema "épico" |

### Estados

| Estado | PLAY | CUSTOMIZE |
|---|---|---|
| **Sem personagem** (1.ª vez) | Abre **Nome + Género** → criação | Abre **Nome + Género** → criação |
| **Com personagem** | Entra no hub (Setor 07) | Aviso: *"Depois de entrares na cidade, voltar a girar custa."* → Confirmar → sala de Atribuição (paga) |
| **Contrato ativo** | Retoma o contrato (se aplicável) | Bloqueado com aviso |

> **Nota:** o CUSTOMIZE só é **gratuito antes do primeiro PLAY**. Depois, abre a mesma sala mas com preços em Chrome.

---

## 2. Fluxo do primeiro arranque

```
Título
  └─ PLAY / CUSTOMIZE
       └─ [INSERIR NOME] [ESCOLHE O TEU GÉNERO]
             └─ Criação de Personagem (ver [[Criação de Personagem (UI)]])
                   └─ ATRIBUIR
                         └─ Cinemática obrigatória (não skippable)
                               └─ Hub · Setor 07
```

---

## 3. Menu de pausa (ESC)

Painel lateral esquerdo (não full-screen) para não cortar a cidade:

```
┌─────────────────────┐
│  CONTINUAR          │
│  PERSONAGEM         │
│  INVENTÁRIO         │
│  HABILIDADES        │
│  CONTRATO           │
│  DEFINIÇÕES         │
│  ─────────────      │
│  SAIR PARA O MENU   │
└─────────────────────┘
```

| Separador | Conteúdo |
|---|---|
| **Personagem** | Nome, género, raça, nível, atributos, reputação, traços raciais |
| **Inventário** | Ver [[Inventário e Habilidades]] |
| **Habilidades** | Árvores de raça/classe, traits, implantes |
| **Contrato** | Contrato ativo, objetivos, tempo, risco, recompensa; abandonar (com penalização) |
| **Definições** | Áudio, vídeo, controlos, HUD, acessibilidade |

- A pausa **não pára** o servidor — só o jogador. Se estiveres num contrato com tempo, o tempo continua a correr (aviso visível).
- Fechar com ESC ou clique fora.

---

## 4. Terminal do hub

No Setor 07, um **terminal físico** (e o atalho `M`) abre o menu de serviços. Não é uma loja de ícones coloridos: é um **sistema de registo**.

| Serviço | O que faz |
|---|---|
| **Posto do Registo** | Girar Aparência · Raça · Traits · mudar nome |
| **Mural de Contratos** | Contratos únicos (seed), risco, recompensa, facção |
| **Cofre de Traits** | Equipar/guardar as 12 traits do cofre |
| **Instrutor** | Trocar estilo, árvore de classe, reespecializar |
| **Clínica** | Curar, respec de atributos, remover cyberpsicose |
| **Cabeleireiro** | Trocar cor/corte de cabelo |
| **Mercado Negro (Dr. Lim)** | Re-atribuição barata e arriscada; itens raros; mnes |
| **Loja** | Armas, armadura, mods, consumíveis |

Regras:
- Durante um contrato ativo, só o **Inventário** e as **Definições** abrem.
- O terminal mostra sempre o **Chrome** disponível no canto superior direito.
- As ações pagas mostram o custo **antes** do botão de confirmar.

---

## 5. Definições

| Grupo | Opções |
|---|---|
| **Áudio** | Master · Música · Efeitos · Voz/ambiente · Mute com foco perdido |
| **Vídeo** | Qualidade (Baixa/Média/Alta) · Sombras · Chuva · Bloom · Distância de visão |
| **Controlo** | Sensibilidade · Inverter Y · Rebind (PC) · Vibração (mobile) |
| **HUD** | Escala (80–130%) · Números de dano · Barra de stamina · Minimapa bússola |
| **Acessibilidade** | Modo daltónico (telégrafos por forma) · Reduzir movimento · Tamanho do texto · Legendas |
| **Idioma** | Português · English |

---

## 6. Linguagem visual (design system)

### Cores

| Token | Hex | Uso |
|---|---|---|
| **Fundo** | `#0A0C10` | Overlay, painéis |
| **Painel** | `#11151C` (85%) | Cartões, menus |
| **Linha** | `#2A3140` | Bordas de 1 px |
| **Texto** | `#E8ECF2` | Principal |
| **Texto muted** | `#8A94A6` | Secundário, labels |
| **Ciano** | `#5FD4E8` | Interação, foco, neutro |
| **Magenta** | `#E85FA8` | Perigo, Ruído, Estigma |
| **Âmbar** | `#F0B24A` | Chrome, dinheiro, recompensa |
| **Verde** | `#7FD99A` | Cura, positivo (raro) |

### Tipografia

| Uso | Fonte Roblox | Tamanho base |
|---|---|---|
| Títulos | `GothamBold` caixa alta, tracking +2 | 28–48 |
| Corpo | `Gotham` | 14–16 |
| Números / dados | `RobotoMono` | 14–20 |
| Labels | `GothamMedium` caixa alta | 10–11 |

### Componentes

- **Cantos:** raio 2–4 px (nunca "pill").
- **Bordas:** 1 px; hover/focus troca só a cor da borda.
- **Sombras:** nenhuma difusa; um leve *scanline* ou ruído estático (2–3%).
- **Botão primário:** fundo ciano 95%, texto `#0A0C10`; hover clareia 5%.
- **Botão secundário:** transparente, borda `#2A3140`.
- **Perigo:** borda/texto magenta; confirmar exige **hold 0,8 s**.
- **Raridades:** Comum `#8A94A6` · Incomum `#5FD4E8` · Raro `#7C8CFF` · Épico `#E85FA8` · Lendário `#F0D27A` (com brilho lento).

### Movimento

| Ação | Duração | Curva |
|---|---|---|
| Abrir painel | 0,18 s | ease-out |
| Fechar | 0,14 s | ease-in |
| Reveal de giro | 0,8 s | scanline + flash de raridade |
| Hover | 0,08 s | linear |
| Transição de ecrã | 0,35 s | fade para preto |

**Proibido:** bounce, elastic, confetti, arco-íris, emojis, botões gordos e arredondados.

---

## 7. Escala e dispositivos

- Base de desenho: **1280 × 720**; tudo dentro de um `UIScale` que segue a altura do ecrã.
- **Margem de segurança:** 24 px.
- **PC:** painéis laterais (380 px) + cena visível.
- **Mobile:** painéis passam a *bottom sheet* (60% da altura), botões ≥ 48 px, texto mínimo 14 px.
- **Ultra-wide:** a cena ganha; os painéis mantêm largura fixa.

---

## Referências visuais

> [!abstract] Moodboard completo, fontes e o que **evitar** em cada imagem: [[Referências Visuais]].

**01 · Ecrã de título — Cyberpunk 2077**
![[ref-01-titulo-cp2077.jpg|620]]
*A cena 3D é o menu: logótipo no canto, opções em coluna de texto, um só acento de cor. É o alvo do nosso ecrã de título (trocar o amarelo por ciano).*

**02 · Ecrã de título — The Ascent**
![[ref-02-titulo-ascent.jpg|620]]
*Botões em rail vertical sobre a cidade; o menu parece um painel pendurado na cena. Copiar a estrutura, não o vermelho.*

**03 · Pausa — Cyberpunk 2077**
![[ref-03-pausa-cp2077.jpg|620]]
*Painel lateral sobre o mundo desfocado, mesmo alinhamento do menu principal. A nossa pausa (ESC) segue este modelo.*

**04 · Mural de Contratos — Bart Haduch (mission select)**
![[ref-04-mural-contratos.jpg|700]]
*Resumo à esquerda · cartaz ao centro · perfil à direita · fita de contratos em baixo com "BLOQUEADO" no fim. É o layout do terminal do 07.*

**05 · Terminal / loja — Anna Kuźmińska (UI art CP2077)**
![[ref-05-terminal-loja.jpg|520]]
*Painéis retangulares repetidos, preços em número grande, etiquetas técnicas. O terminal existe dentro do mundo — é uma máquina no 07, não uma página de loja.*

---

## Ligações

- [[Visão Geral]] · [[Criação de Personagem (UI)]]
- [[HUD]] · [[Inventário e Habilidades]] · [[Referências Visuais]]
- [[Criação de Personagem]] · [[Historia-Enredo]]

---

## Decisões por fechar

- [ ] O ecrã de título mostra o personagem do jogador ou uma silhueta genérica?
- [ ] O terminal do hub é físico (NPC/ecrã) ou um atalho `M` em qualquer lado?
- [ ] Música no menu: sim (tema próprio) ou só ambiente?
- [ ] A pausa deve **pausar** contratos single-player ou o tempo continua (como escrito)?
- [ ] O menu tem "Jogar com amigos" (co-op) previsto ou nem aparece?
