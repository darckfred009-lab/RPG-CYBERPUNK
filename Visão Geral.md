---
status: rascunho
tags:
  - chromehaven
  - fundacao
atualizado: 2026-12-14
---

# Visão Geral

> **Pitch:** Chromehaven sobreviveu ao fim do mundo vendendo pedaços de si mesma. Tu és um cidadão **sem registo** — e a cidade vai decidir por ti o que tu és. Só te resta subir com o corpo que te deram.

---

## Ficha rápida

| Campo | Valor |
|---|---|
| **Nome** | Chromehaven |
| **Género** | RPG de ação · gacha de identidade · progressão por personagem |
| **Plataforma** | Roblox (PC primeiro, mobile depois) |
| **Perspetiva** | Terceira pessoa (R6 / câmara sobre o ombro) |
| **Tom** | Cyberpunk sujo + anime sério. Chuva, neon frio, silêncio. Sem humor de simulador. |
| **Duração de sessão alvo** | 10–25 min |
| **Estado** | Pré-alpha (criação de personagem + hub a funcionar) |

---

## A ideia em uma frase

**Não escolhes quem és — a cidade atribui-te um corpo, uma raça e três traits, e tu tens de fazer disso uma lenda.**

O gacha não é de *personagens* que colecionas. É da **tua própria identidade**: cada personagem é uma tiragem, e viver com ela é o jogo.

---

## Pilares de design

1. **Identidade é a build.**
   Aparência, raça e traits não são cosméticos: definem árvores, estilos de luta e o que consegues sequer equipar. Um rosto é uma sentença.

2. **A cidade é o antagonista.**
   Chromehaven não é um mapa — é uma instituição. Cobra renda, cobra memórias, cobra corpo. Cada sistema do jogo deve parecer uma cláusula do contrato.

3. **Giros separados, consequências juntas.**
   Giras a aparência, a raça e cada trait **individualmente**. Nunca um "reroll tudo". Quem quer mudar a segunda trait gira só a segunda — e paga por isso.

4. **Combate legível, não espetáculo.**
   Poucos botões, muita leitura: postura, distância, recurso (Chrome). O jogador deve sentir que perdeu por uma decisão, não por falta de números.

5. **Estética contida.**
   Nada de cores saturadas por todo o lado, nada de ícones gordos e fofos. Preto, cinza, azul frio, magenta só onde dói. A cara é uma imagem pintada, não uma banda desenhada.

---

## Loop central

```
Hub (Setor 07)
   │
   ├─► Girar identidade  ──► Aparência / Raça / Trait I / Trait II / Trait III
   │                          (cada uma com o seu próprio giro e custo)
   │
   ├─► Preparar build    ──► Implantes · Estilo de Luta · Arma
   │
   ├─► Sair para a cidade ─► Combate · Contratos · Exploração
   │
   └─► Voltar com loot    ─► Chrome · Módulos · Memórias · Reputação
```

**Sessão típica:** entrar no hub → ver o estado do contrato → girar o que está em falta → um contrato de 10 minutos → extrair → gastar → sair.

---

## Os Giros (spins)

O coração do jogo. **Cinco pistas independentes**, cada uma com o seu botão, o seu custo e a sua raridade.

| Giro | O que decide | Pode ser repetido? | Impacto |
|---|---|---|---|
| **Aparência** | Rosto (olhos, sobrancelhas, nariz, boca, extras), cabelo, cor de íris | Sim, barato | Social / cosmético persistente |
| **Raça** | [[Lista de Raça\|Raça]] e [[Árvore de cada Raça\|árvore de habilidades]] | Sim, muito caro | Alto — define o teto |
| **Trait I** | 1.ª passiva | Sim, individual | Médio-alto |
| **Trait II** | 2.ª passiva | Sim, individual | Médio-alto |
| **Trait III** | 3.ª passiva | Sim, individual | Médio-alto |

Regras:
- **Nunca se gira tudo de uma vez.** Quem quer mudar a Trait II gira só a II; as outras ficam intactas.
- Cada pista tem o seu **histórico** (as últimas 3 tiragens ficam visíveis antes de confirmares).
- Traits podem ser **guardadas** num "cofre" e trocadas mais tarde — mas nunca duplicadas.
- A raridade é visível **antes** de gastar (a cidade mostra-te o que está em jogo, não o resultado).

> [!info] Integração com a lore
> Os giros não são um menu — são um ato da cidade. Chama-se **Atribuição**: o Registo decide o corpo com que chegas. Voltar a girar é *recorrer* (legal, caro) ou pagar a um intermediário (ilegal, arriscado). Ver [[Historia-Enredo]].

> [!note] Além dos giros
> O menu inicial tem **PLAY** e **CUSTOMIZE** (giros livres antes do primeiro PLAY). Na criação há ainda **uma escolha**: o **Estilo Inicial** (arma inicial) — Bruto · Lâmina · Lança · Gatilho · Técnico. Ver [[Criação de Personagem]].

---

## O que o jogo **não** é

- ❌ Simulador de vida / hangout. O hub é uma sala de espera com consequências, não um parque.
- ❌ Editor de personagem com sliders. **Não há barra de customização** — a cara é tirada, não esculpida.
- ❌ Gacha de coleção de heróis. Não tens 40 personagens; tens **uma** e vives com ela.
- ❌ Pay-to-win. O que se compra é **tentativas e tempo**, nunca poder direto em combate.
- ❌ Fantasia heroic. Não há "o escolhido". Há gente a pagar contas.

---

## Referências de tom

- **Jogos:** Deepwoken (cara/identidade, PVP/PVE), Cyberpunk 2077 (cidade-instituição), Lobotomy Corporation / Limbus (burocracia cruel), Dark Souls (peso das escolhas).
- **Anime/Manga:** *Ghost in the Shell*, *Blame!*, *Akira*, *Texhnolyze*, *Chainsaw Man* (humor seco e raro).
- **Visual:** chuva constante, névoa azul, letreiros monocromáticos, interiores apertados e húmidos.

---

## Escopo da v1

| Incluído | Fora (por agora) |
|---|---|
| Criação por giros + hub | Mundo aberto |
| Setor 07 jogável | 12 setores completos |
| 5 estilos de luta | PvP ranqueado |
| ~12 implantes | Árvore completa de todas as raças |
| 1 arco narrativo (Ato I) | Finais múltiplos |

> [!question] Contradição a decidir
> A tabela põe **"árvore completa de todas as raças"** fora da v1 — mas as seis já estão escritas em [[Árvore de cada Raça]] (e os cinco estilos em [[Árvore de Classe de Luta]]). Escolher: saem as **seis** na v1, ou só as três mais comuns (Humanos · Chrome-Blood · Pureblood) e as Épicas/Lendárias ficam para a Cidade Grande?

---

## Definição de "divertido"

1. O jogador consegue explicar a build dele em **duas frases**.
2. Perder um combate ensina algo concreto.
3. Um giro mau cria uma **história**, não frustração.
4. Sair do hub deve doer um pouco — e voltar deve aliviar.

---

## Ligações

- [[Lore e Mundo]] — a cidade, a Fenda, as raças
- [[Historia-Enredo]] — o que acontece e porquê
- [[Cidade Chromehaven]] · [[Locais Importantes]] · [[Facções]] — o cenário, os sítios e quem manda
- [[Criação de Personagem]] · [[Criação de Personagem (UI)]]
- [[Lista de Raça]] · [[Sistema de Implantes]] · [[Lista de Implantes]] · [[Cyberpsicose]] · [[Mecânicas de Combate]]
- [[Menu Principal]] (hub) · [[HUD]]

---

## Decisões por fechar

- [ ] Nome definitivo do hub (Setor 07? "A Boca"? "Estação")
- [x] Aparência: **grátis no CUSTOMIZE**; em jogo custa Chrome (baixo)
- [x] Raça: giro livre no CUSTOMIZE; em jogo custa Chrome (alto) — ver [[Lista de Raça]]
- [x] Protagonista **fala** por opções de diálogo, sem voice acting — ver [[Historia-Enredo]]
- [ ] Existe PvP no Ato I ou só PvE? (a arena abre no nível 25 — ver [[Mecânicas de Combate]])
