---
status: rascunho
tags:
  - chromehaven
  - implantes
  - cyberpsicose
atualizado: 2026-12-15
---

# Cyberpsicose

> *"Não é loucura. É o corpo a tentar sair de um contrato que não assinou."*
> — Irmã Sable, Igreja da Carne

> **O que é isto:** a barra que mede o **preço mental** do metal. Sobe com o excesso de implantes e com o uso das ativações, desce com descanso e tratamento, e aos **100%** o corpo age sem o dono. As regras de tolerância estão em [[Resistência a Implantes]]; o catálogo em [[Lista de Implantes]]; os efeitos em combate em [[Mecânicas de Combate]].

---

## O que é

A cyberpsicose **não é uma doença mental e não é possessão**. É o sistema nervoso a perder a arbitragem: o implante responde mais depressa do que a pessoa, e o corpo começa a tratar o mundo como um problema de engenharia.

Na cidade, ninguém diz "estou com cyberpsicose". Dizem **"estou a rachar"**, **"tenho a barra em cima"** ou, no N7, **"já ouço o metal"**.

> [!warning] Não confundir com o Ruído
> O Ruído vem do **Estático** e do sítio onde estás. A cyberpsicose vem do **metal dentro de ti**. Um Hollowed pode ouvir o Ruído sem ter um único implante — e um Synth-kin pode rachar sem nunca se aproximar da Fenda. Ver a tabela no fim.

---

## A barra

| Propriedade | Valor |
|---|---|
| **Escala** | 0–100% |
| **Sobrecarga** | sempre aos **100%** |
| **Desce sozinha?** | Só **abaixo do limiar pessoal** (ver abaixo) |
| **Limiar pessoal** | `VON × 1,5 + CIB × 0,5` (máx. 100) |
| **Visível?** | Sempre no HUD, por baixo da barra de Chrome |
| **Persiste?** | Sim, entre contratos — só o descanso e o tratamento a baixam |

### O limiar pessoal

O limiar é a fronteira entre **recuperar** e **ficar preso**.

- **Abaixo do limiar:** fora de combate, a barra desce **1%/s** até esse valor.
- **Acima do limiar:** a barra **não desce sozinha**. Ficas com ela até pagares por ela — dose neutra, sono, purga ou Igreja.
- Exemplo: VON 30 · CIB 40 → `45 + 20 = 65`. Um personagem com a barra a 80 fica **preso aos 80** até se tratar. Um com a barra a 40 desce até 0.

> É aqui que a **Vontade** se paga. Dois personagens com a mesma tolerância podem ter bars completamente diferentes — porque um consegue limpar-se e o outro vive com o metal a falar.

---

## Como sobe

| Fonte | Ganho |
|---|---|
| **Ativar um implante dentro da margem** | **0** — o metal que cabe não morde |
| **Ativar um implante acima da margem** | +3% (I) · +5% (II) · +8% (III) · +12% (IV) · +16% (V) |
| **Passar o dia acima da tolerância** | +2% por cada 10 de excesso (máx. +20%/dia) |
| ***Overclock*** (Chrome-Blood) | +6% |
| ***Queimar a 100%*** (nó) | +10% |
| **Nós de topo com custo** | +10% por uso, quando indicado na árvore |
| **EMP sofrido** | +5% |
| **Implantes Corista** (*Coro*, *Olho do Estático*) | +6% a +8% por ativação |
| **Presenciar uma Sobrecarga** | +2% (o corpo aprende a ter medo) |
| **Voltar de uma morte** | +10% |

> [!tip] A regra que dá sentido ao sistema
> **Dentro do orçamento, o metal é grátis.** A barra só se mexe quando o jogador quer mais do que o corpo dele tem. É uma escolha, não um imposto.

---

## Como desce

| Método | Quanto | Custo | Onde |
|---|---|---|---|
| **Sair de combate** | −1%/s **até ao limiar** | — | — |
| **Dormir no hub** | −25% | 1 noite | casa / cubículo |
| **Dose neutra** | −20% | 1 dose de Chrome | consumível |
| **Nó *Dissipar*** | −15% ao sair de combate | — | árvore Chrome-Blood |
| **Purga na clínica** | **−100%** | 800 Chrome · 1 dia | A Retífica (Dr. Lim) |
| **Retiro na Igreja** | −60% | 3 dias · sem Chrome | Os Claustros |
| **Repouso forçado** | −40% | 1 dia de contrato perdido | qualquer cama |

- **Nunca desce a 0 sozinha por combate:** o combate só a leva até ao limiar. A diferença entre 65 e 0 é **tratamento** — e é isso que faz do hub um sítio importante.
- **Purga** é o único método que limpa tudo, e é caro de propósito: a clínica cobra por cada vez que o jogador decide empilhar metal.

---

## Estádios

| Barra | Estádio | Efeito |
|---|---|---|
| **0–49** | **Silêncio** | Nada mecânico. A partir dos 25, veias visíveis nos pulsos. |
| **50–69** | **Formigueiro** | −5% precisão · +5% dano tecnológico · som de estática no áudio |
| **70–89** | **Dissociação** | −10% precisão · +10% dano · −10 VON · o HUD falha (nomes de aliados aparecem como `?`) |
| **90–99** | **Ruptura** | −15% precisão · +15% dano · −20 VON · **não podes usar kits médicos** (o corpo recusa) |
| **100** | **Sobrecarga** | ver abaixo |

> Os estádios são **estado do personagem**, não do combate: aplicam-se também no hub e nos diálogos. [[Mecânicas de Combate]] repete os mesmos números para consulta rápida.

### 100% — Sobrecarga

Durante **6 segundos**, o corpo age sozinho:

- Ataca automaticamente o alvo mais próximo — **aliados incluídos** se estiverem no caminho.
- Não podes esquivar, bloquear, usar item ou habilidade.
- No fim: a barra cai para **50%** e ficas **Exposto** durante **10 s** (+20% dano recebido).

**O que o jogador pode fazer:** correr para longe dos aliados antes de chegar a 100, gastar uma dose neutra aos 90, ou aceitar a Sobrecarga como bomba num combate sozinho.

> A Sobrecarga **não é aleatória**: é o resultado de uma barra que o jogador viu a subir. Nunca deve ser uma surpresa.

---

## Cicatrizes

Cada Sobrecarga deixa marca. Não há barra limpa depois de três.

| Sobrecargas | Cicatriz | Efeito |
|---|---|---|
| **1** | **Mão Trémula** | −3 de tolerância · −5 VON |
| **2** | **Olho Rachado** | +10% dano · −10% cura recebida |
| **3** | **Rachado** | A barra **nunca desce abaixo de 20%**; NPCs comuns recusam servir-te |

- **Reparar uma cicatriz:** 2 500 Chrome na clínica; 1 por vez.
- As cicatrizes **contam para a história**: um personagem *Rachado* tem diálogo próprio com a Igreja, com os Coristas e com o Consórcio — que lhe oferece "tratamento" em troca do registo.

---

## Por raça

| Raça | Como a barra se comporta |
|---|---|
| [[Humanos]] | normal — 100 de tolerância, limiar por VON e CIB |
| [[Chrome-Blood]] | tolerância 125, mas a barra enche **como se fossem 100** (`×0,8`); *Overclock* custa +6% |
| [[Pureblood]] | **não tem barra** — sem metal, sem fatura |
| [[Synth-kin]] | limiar **−10%** (o corpo é fábrica, não é pessoa); EMP custa +10% |
| [[Hollowed]] | acumula **25% mais devagar**, mas o Ruído faz o dobro do dano |
| [[Riftborn]] | normal — mas *Rasgo* e Ecos somam **+50%** ao ganho (proposta) |

---

## Cyberpsicose vs. Ruído

| | **Cyberpsicose** | **Ruído** |
|---|---|---|
| **Origem** | Metal dentro do corpo | Estático à volta |
| **Sinal** | Veias, tremor, voz que não é tua | Estática, sussurros, sombras desalinhadas |
| **Sobe com** | Excesso de tolerância, ativações | Proximidade da Fenda, Ecos, zonas do N7 |
| **Desce com** | Sono, dose neutra, purga, Igreja | Sair da área, VON alta |
| **Quem sofre mais** | Chrome-Blood, Synth-kin | Hollowed, Riftborn |
| **Em combate** | −precisão, +dano, Sobrecarga | −15% precisão, −10 VON |
| **Cura** | Clínica, Igreja | Sair do sítio, *Mente de Ferro* |

> Um personagem pode ter as duas ao mesmo tempo — e é aí que a cidade o interna.

---

## Na narrativa

- **Aos 70%**, o corpo é visível: as veias brilham, a voz falha, os olhos perdem o foco. NPCs reagem — alguns recusam-se a negociar, outros cobram mais.
- **O Consórcio** oferece tratamento grátis a quem se regista. É verdade: a purga funciona. O preço está na letra pequena.
- **A Igreja da Carne** oferece o retiro sem cobrar Chrome — e usa o tempo para converter.
- **Os Coristas** não chamam a isso doença. Chamam-lhe **"o metal a acordar"** e oferecem implantes que a aceleram.
- **Contratos** podem exigir um limite: *"Só aceito rachados abaixo de 50."* — e a barra passa a ser um requisito de missão.

---

## Na UI e no HUD

- **Barra** imediatamente por baixo da de Chrome, mais fina, com o **limiar** marcado por um traço.
- **Cores:** ciano até ao limiar · âmbar até 90 · magenta acima de 90.
- **Sinais:** intensidade das veias no modelo, tremor de câmara a partir de 70, estática no áudio.
- **Tooltip:** `Cyberpsicose 74% · estádio Dissociação · limiar 65`.
- **Aviso de compra** (no ecrã de implantes): *"Vais ficar 6 acima da tolerância. +5%/dia."*
- **Mobile:** a barra colapsa num anel à volta do retrato; o estádio aparece por cor.

---

## Implementação

- **Servidor** guarda `cyber = 0…100`, `limiar`, `cicatrizes`.
- **Só sobe por eventos** explícitos: `ImplantActivated`, `DayPassed`, `Overclock`, `EMP`, `Respawn`. Nunca por tick contínuo.
- **Desce** por `Rest`, `Purge`, `NeutralDose`, `CombatEnd` (até ao limiar).
- **Aos 100:** corrotina de 6 s no servidor; o cliente só reproduz. Se o cliente mandar um ataque durante a Sobrecarga, o servidor ignora.
- **Guardar o estádio**, não a cor: `stage = stageFor(cyber)`.
- Eventos: `CyberChanged`, `CyberStageChanged`, `OverloadStarted`, `OverloadEnded`, `ScarGained`.

---

## Ligações

- [[Resistência a Implantes]] — o orçamento que alimenta a barra
- [[Sistema de Implantes]] · [[Lista de Implantes]]
- [[Árvore de Poder de Implantes]] · [[Árvore de cada Raça]] — nós que mexem na barra
- [[Mecânicas de Combate]] · [[Atributos]] · [[Traits]] · [[HUD]]

---

## Decisões por fechar

- [ ] A barra desce entre contratos **até ao limiar** (proposto) ou até 0?
- [ ] A **Sobrecarga** pode matar aliados/NPCs de forma permanente? (já em aberto em [[Mecânicas de Combate]])
- [ ] As **cicatrizes** são 3 no total ou uma por cada 100% alcançado (ilimitadas)?
- [ ] O **Riftborn** ganha +50% com *Rasgo* ou fica igual aos humanos?
- [ ] A **purga** de 800 Chrome é por nível ou sobe com a barra?
- [ ] A Igreja da Carne pode **recusar** tratar quem tem implantes militares?
