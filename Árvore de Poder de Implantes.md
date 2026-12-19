---
status: rascunho
tags:
  - chromehaven
  - habilidades
  - arvores
  - implantes
atualizado: 2026-12-15
---

# Árvore de Poder de Implantes

> *"O implante não te dá poder. Dá-te uma dívida com juros."*

> **O que é isto:** a **terceira árvore** do personagem — o que o corpo compra quando já tem metal dentro. Define o **Poder** de cada implante (I–V), quantos **Pontos de Núcleo** existem e os **12 nós** que ligam zonas diferentes. As regras comuns estão em [[Como funcionam as Árvores]].

> [!info] Onde estão os números
> O Poder I–V, os slots, os preços e a manutenção vivem em [[Sistema de Implantes]] e [[Lista de Implantes]]; a conta do corpo em [[Resistência a Implantes]]; e o preço em sanidade em [[Cyberpsicose]]. Esta nota define só a **árvore** que se constrói por cima disso.

---

## O que é o "Poder"

Cada implante tem um **Poder de I a V**, que define o efeito base, o custo em Chrome e o requisito de CIB. O Poder é **do item**, não do jogador: compra-se, rouba-se ou encontra-se.

| Poder | Nome | CIB mínimo | Tolerância usada | Efeito base | Onde se encontra |
|---|---|---|---|---|---|
| **I** | Civil | — | 5% | +pequeno (ex.: +5% precisão) | Clínicas legais, lojas |
| **II** | Profissional | 20 | 10% | habilidade curta, sem dano | Mercado da Chuva |
| **III** | Militar | 35 | 18% | habilidade com dano | Frente, Garras, contratos |
| **IV** | Experimental | 45 | 28% | habilidade + efeito de área | Matadouro, Coletores |
| **V** | Protótipo | 55 | 40% | muda uma regra (ex.: 2 implantes na mesma zona) | Ato III, Cidade Grande |

- **Poder não sobe com o nível.** Um implante de Poder II aos 40 anos continua a ser Poder II.
- **Potência** (o número que o implante faz) já escala com CIB: `+CIB × 0,5%` nos efeitos activos (ver [[Atributos]]).
- O que a árvore faz é **ligar zonas** — não é uma segunda barra de potência.

---

## Pontos de Núcleo

| Fonte | Quantos | Nota |
|---|---|---|
| **CIB 30, 40, 50, 60, 70, 80** | 6 | 1 ponto por cada 10 de CIB acima de 20 |
| **Implante de Poder IV ou V instalado** | até 6 | 1 ponto por implante, máximo 6 |
| **Total** | **12** | Igual às outras duas árvores |

> O corpo paga, o corpo aprende: os pontos não vêm de matar, vêm de **ter metal dentro**.

---

## Ramos

Três ramos, quatro nós cada. Como nas outras árvores: I → II → III → IV, 1 ponto por nó.

### Ramo I — Corpo
*O que aguenta.*

| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Fibra** | Passivo | +10% vida máxima por implante de pele ou coluna. | — |
| II | **Blindagem** | Passivo | +5% redução de dano por implante de pele ou braço. | Poder II instalado |
| III | **Servo** | Passivo | Braços implantados: +15% dano e −15% custo de stamina. | CIB 35 |
| IV | **Corpo Novo** | Regra | A tolerância usada conta **−15%** para cyberpsicose: o corpo aceita o que tem. | CIB 50 |

### Ramo II — Sentido
*O que vê.*

| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Lente** | Passivo | +10% precisão com óptica; zoom +20%. | — |
| II | **Filtro** | Passivo | Imune a cegueira e fumo; vês no escuro e através do Ruído. | Óptica instalada |
| III | **Leitura** | Passivo | Vês vida, tolerância e implantes do alvo marcado. | CIB 30 |
| IV | **Olho Aberto** | Regra | 1×/combate: vês o próximo ataque 0,5 s antes e ganhas +20% desvio durante 2 s. | CIB 40 |

### Ramo III — Rede
*O que manda.*

| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Antena** | Passivo | +1 alvo de drone; alcance de hacking +30%. | — |
| II | **Malha** | Passivo | Aliados a 10 m ganham +5% precisão (sinapse partilhada). | CIB 30 |
| III | **Nó** | Passivo | Guardas **2** habilidades de implante no HUD (slot 3 duplo). | CIB 40 |
| IV | **Root** | Regra | 1×/contrato: tomas um sistema do cenário — porta, câmara ou drone — durante 30 s. | CIB 45 |

> **Regra de ouro:** nenhum nó desta árvore dá uma habilidade nova. Todos **melhoram implantes que já tens**. Sem implantes, a árvore não faz nada.

---

## Requisitos por zona

| Zona | Slots base | O que a árvore espera |
|---|---|---|
| Cabeça | 1 | óptica (Lente, Filtro, Leitura) |
| Olhos | 1 | óptica, mira smart |
| Braços | 2 | Servo, Blindagem |
| Coluna | 1 | Fibra, Antena |
| Pele | 1 | Fibra, Blindagem |
| Pernas | 1 | movimento, quedas |
| **Extra racial** | +2 Synth-kin · +1 Chrome-Blood · +1 Humanos | o que a raça permitir |

> Ver [[Inventário e Habilidades]] para os slots e [[Atributos]] para os gates de CIB (militares 35, drones 30, hacking 25).

---

## Tolerância, cyberpsicose e o preço

- A árvore **não aumenta** a tolerância — só o *Corpo Novo* (IV) reduz o que ela pesa.
- Nós de topo **podem** custar cyberpsicose quando o próprio nó o diz — **nenhum desta árvore o faz**: aqui o preço é **slots e Chrome**.
- **Acima da tolerância:** a barra sobe com o excesso e com as ativações feitas acima da margem. Um nó como *Corpo Novo* compra margem, não imunidade.
- **Pureblood:** 0% de tolerância — a árvore fica **fechada** (sem implantes, sem pontos). Os bio-enxertos contam para *Fibra* e *Blindagem*, não para o resto.
- **Hollowed:** 75% — chega aos **6 pontos de CIB** e, no máximo, a **1 implante de Poder IV**; os nós IV de *Corpo* e *Rede* ficam quase sempre fora de alcance.
- **Synth-kin:** 150% e +2 slots — é a raça que faz esta árvore render por inteiro.

---

## Três builds

| Build | Ramos | Como se joga |
|---|---|---|
| **Tanque de metal** (Synth-kin) | Corpo 4 · Sentido 2 · Rede 2 | Aguenta, cura-se em oficina, dispara com óptica. Lento e difícil de matar. |
| **Olho que hackeia** (Chrome-Blood) | Sentido 4 · Rede 4 | Marca, lê e desliga. Vive de informação e de EMP. |
| **Mão que constrói** (Humano) | Rede 4 · Corpo 3 | Drones, malha para aliados, Root em portas. O melhor em contratos, o pior em duelos. |

---

## Ligações

- [[Como funcionam as Árvores]] — regras, orçamento, respec
- [[Sistema de Implantes]] · [[Lista de Implantes]] · [[Resistência a Implantes]] · [[Cyberpsicose]]
- [[Árvore de cada Raça]] · [[Árvore de Classe de Luta]]
- [[Atributos]] · [[Inventário e Habilidades]] · [[Progressão e Níveis]]

---

## Decisões por fechar

- [ ] Os Pontos de Núcleo vêm de **CIB + Poder IV/V** (proposto) ou só de **CIB**?
- [ ] Desinstalar um implante de Poder IV/V **retira** o ponto e obriga a refazer a árvore?
- [ ] *Corpo Novo* reduz a cyberpsicose **acumulada** ou só a **futura**?
- [ ] Um implante de Poder V pode ocupar a **mesma zona** que outro (2 na cabeça)?
- [ ] Pureblood: os bio-enxertos contam para **Pontos de Núcleo** ou ficam fora da árvore?
