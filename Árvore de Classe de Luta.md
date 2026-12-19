---
status: rascunho
tags:
  - chromehaven
  - habilidades
  - arvores
  - combate
atualizado: 2026-12-15
---

# Árvore de Classe de Luta

> *"A rua não te ensina um estilo. Ensina-te o teu."*

> **O que é isto:** os **12 nós** de cada um dos cinco estilos — 3 ramos × 4 nós, 60 nós no total. As regras comuns estão em [[Como funcionam as Árvores]]; o estilo em si (arma, recurso, habilidades base) está em [[Estilos de Luta]].

**Como se lê:** pontos de Classe vêm da **Maestria** do estilo — 1 ponto por nível de maestria, até 12. Só o estilo **activo** tem árvore acessível, mas a maestria de cada estilo fica guardada quando trocas.

---

## Resumo

| Estilo | Atributo | Recurso | Ramo de dano | Ramo de defesa | Ramo de assinatura |
|---|---|---|---|---|---|
| **Bruto** | FOR | Impacto 0–5 | Demolidor | Inabalável | Pressão |
| **Lâmina** | DES | Fio 0–6 | Cortes | Dança | Execução |
| **Lança** | FOR + DES | Distância | Estocada | Guarda | Impulso |
| **Gatilho** | DES (+CIB) | Mira 0–5 | Tiro Certeiro | Frieza | Chumbo |
| **Técnico** | CIB | Carga 0–100 | Enxame | Invasão | Sobrecarga |

> **Regra de estilo:** o nó IV de cada ramo usa o **recurso** do estilo. Se não tiveres recurso, o nó não dispara — não é um botão novo, é uma forma de o gastar.

---

## Bruto

**Recurso:** Impacto (0–5), 1 por golpe de impacto. **Base:** *Martelada* · *Pancada de Chão*.

### Ramo I — Demolidor
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Quebra-Ossos** | Passivo | +20% de quebra de guarda. | — |
| II | **Balanço Pesado** | Passivo | O golpe pesado acerta em arco (até 2 alvos). | — |
| III | **Onda de Choque** | Passivo | *Pancada de Chão* custa 2 Impacto e empurra 3 m. | FOR 35 |
| IV | **Terra Aberta** | Ativa | 5 Impacto: fenda de 6 m — Atordoa 1,5 s e deixa Exposto 4 s. | FOR 40 |

### Ramo II — Inabalável
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Punho de Ferro** | Passivo | Bloquear reduz 70% do dano e o contra-ataque seguinte faz +50%. | — |
| II | **Escudo Vivo** | Passivo | +15% vida máxima com escudo equipado. | — |
| III | **Teimosia** | Passivo | −30% duração de atordoamento. | VIG 35 |
| IV | **Muralha** | Ativa | 4 s imóvel: −50% dano recebido, imune a empurrão; aliados atrás de ti −20%. | VIG 40 |

### Ramo III — Pressão
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Empurrão** | Passivo | +2 m de empurrão; 10 dano extra se o alvo bater em parede. | — |
| II | **Agarrão** | Passivo | Agarrar custa −30% stamina; o alvo agarrado faz −25% dano. | — |
| III | **Cabeçada** | Ativa | Atordoa 1 s e gera 2 Impacto. Recarga 12 s. | FOR 30 |
| IV | **Domínio** | Regra | 5 Impacto: imobilizas um alvo 2,5 s e ganhas +20% dano contra ele. | FOR 35 |

> **Fraqueza da árvore:** nada aqui resolve alcance. Um Bruto com 12 pontos continua a perder para um sniper num telhado.

---

## Lâmina

**Recurso:** Fio (0–6), acumula com cortes consecutivos. **Base:** *Corte Duplo* · *Passo de Seda*.

### Ramo I — Cortes
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Corte Aberto** | Passivo | Sangramentos teus fazem +2 dano/s. | — |
| II | **Lâmina Suja** | Passivo | Sangramentos teus duram +2 s. | — |
| III | **Hemorragia** | Passivo | Ataques contra alvos a sangrar geram +1 Fio. | DES 30 |
| IV | **Mil Cortes** | Ativa | 6 Fio: 8 cortes em 1,2 s; cada um aplica sangramento. | DES 40 |

### Ramo II — Dança
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Desvio Fluido** | Passivo | Esquivar custa −20% stamina. | — |
| II | **Meia-Lua** | Passivo | Esquivar em arco corta uma vez (12 dano). | — |
| III | **Sombra** | Passivo | Depois de esquivar: +25% dano no golpe seguinte. | DES 30 |
| IV | **Passo Fantasma** | Regra | 3 esquivas em 4 s: invisível 3 s e o próximo ataque é crítico. | DES 35 |

### Ramo III — Execução
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Golpe Baixo** | Passivo | Cortes nos tendões: −30% velocidade do alvo durante 3 s. | — |
| II | **Finório** | Passivo | +30% dano contra alvos abaixo de 40% de vida. | — |
| III | **Sentença** | Ativa | Executa (hold 1 s) um alvo abaixo de 15% de vida; +2 Fio. | DES 35 |
| IV | **Último Fio** | Regra | 6 Fio: golpe que ignora armadura e executa abaixo de 30%. | DES 40 |

> **Fraqueza da árvore:** armadura pesada e inimigos que punem aproximação. O ramo *Dança* é o seguro; *Cortes* é a aposta.

---

## Lança

**Recurso:** Distância (bónus no alcance ideal, 2–3 m). **Base:** *Estocada* · *Varredura*.

### Ramo I — Estocada
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Ponta de Aço** | Passivo | +15% penetração de armadura. | — |
| II | **Linha Reta** | Passivo | *Estocada* atravessa até 2 inimigos. | — |
| III | **Furo Certeiro** | Passivo | No alcance ideal: +20% dano crítico. | DES 35 |
| IV | **Coração Limpo** | Regra | Estocada carregada no alcance ideal ignora armadura e aplica sangramento interno (5 s). | DES 40 |

### Ramo II — Guarda
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Guarda Longa** | Passivo | Bloqueias com a lança a 3 m (aparas à distância). | — |
| II | **Devolver** | Passivo | Aparar empurra o atacante para o alcance ideal. | — |
| III | **Muro de Pontas** | Passivo | Parado 1 s: zona de 3 m; quem entra leva 15 dano e é empurrado. | FOR 30 |
| IV | **Cerca** | Regra | A zona dura 6 s e os teus ataques dentro dela fazem +15%. | FOR 35 |

### Ramo III — Impulso
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Arranque** | Passivo | +15% velocidade ao recuar. | — |
| II | **Investida** | Passivo | Ataque em corrida: +30% dano, 4 m. | — |
| III | **Salto de Ponta** | Ativa | Salto de 6 m que termina numa estocada. Recarga 14 s. | DES 30 |
| IV | **Quebra-Linha** | Regra | Investida atravessa a guarda (ignora bloqueio) e atordoa 1 s; custa 50 stamina. | FOR 30 · DES 30 |

> **Fraqueza da árvore:** espaços fechados. Dentro de um beco, *Guarda* e *Cerca* perdem metade do valor.

---

## Gatilho

**Recurso:** Mira (0–5), acumula com tiros certeiros. **Base:** *Tiro Certeiro* · *Rolar para Cobertura*.

### Ramo I — Tiro Certeiro
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Olho de Águia** | Passivo | +15% precisão a mais de 10 m. | — |
| II | **Respiração** | Passivo | *Tiro Certeiro* carrega 30% mais rápido e a mira não treme. | — |
| III | **Ponto Único** | Passivo | Críticos com *Tiro Certeiro* geram +1 Mira. | DES 35 |
| IV | **Tiro na Cabeça** | Ativa | 5 Mira: 1 tiro, 2,5× dano, ignora capacete. | DES 40 |

### Ramo II — Frieza
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Recuo** | Passivo | Esquivar recarrega 15% do carregador. | — |
| II | **Tiro em Movimento** | Passivo | −50% penalização de precisão em movimento. | — |
| III | **Sangue-Frio** | Passivo | +20% precisão com vida abaixo de 30%. | DES 30 |
| IV | **Último Tiro** | Regra | Com 1 bala: 3× dano e +50% penetração; acertar devolve 1 Mira. | DES 35 |

### Ramo III — Chumbo
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Rajada Curta** | Passivo | Rajada de 3 tiros sem dispersão. | — |
| II | **Cobertura de Fogo** | Passivo | Inimigos sob fogo: −15% precisão. | — |
| III | **Munição Extra** | Passivo | +30% capacidade de carregador. | FOR 25 |
| IV | **Tempestade** | Ativa | 5 Mira: 4 s de fogo automático sem recarregar e +10% cadência. | DES 35 |

> **Fraqueza da árvore:** corpo a corpo e armaduras contra balas. *Frieza* é a única saída — e exige disciplina de espaço.

---

## Técnico

**Recurso:** Carga (0–100). **Base:** *Marcar Alvo* · *Curto-Circuito*.

### Ramo I — Enxame
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Drone Extra** | Passivo | +1 drone activo (3 no total). | — |
| II | **Drone de Combate** | Passivo | Drones ganham arma (12 dano/tiro) e +25% vida. | CIB 30 |
| III | **Reparo** | Passivo | Drones regeneram 5%/s fora de combate; reparar em combate custa 20 Carga. | CIB 35 |
| IV | **Enxame** | Ativa | 60 Carga: 5 drones durante 10 s. | CIB 45 |

### Ramo II — Invasão
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Varredura** | Passivo | *Marcar Alvo* marca 3 alvos e dá +5% dano extra. | — |
| II | **Interferência** | Passivo | Hackear custa −20% Carga e dura +1 s. | CIB 30 |
| III | **Controle** | Passivo | Podes virar um drone inimigo contra ele durante 6 s. | CIB 35 |
| IV | **Root** | Regra | Desactivas todos os implantes num raio de 8 m por 3 s; custa 80 Carga. | CIB 45 |

### Ramo III — Sobrecarga
| Pos | Nó | Tipo | Efeito | Requisito |
|---|---|---|---|---|
| I | **Célula Extra** | Passivo | +25 Carga máxima. | — |
| II | **Descarga** | Passivo | Armas de choque: +20% dano e +1 s de atordoamento. | — |
| III | **Pulso EMP** | Ativa | EMP de 6 m durante 2 s; custa 40 Carga. | CIB 35 |
| IV | **Sobrecarga Total** | Regra | Esvazias a Carga: pulso de 10 m, 60 dano tecnológico, EMP 4 s; ficas 5 s sem habilidades. | CIB 40 |

> **Fraqueza da árvore:** EMP, drones destruíveis e Pureblood com CIB baixa. Um Técnico sem Carga é um humano com um drone parado.

---

## Que ramo escolher

| Situação | Ramo | Porquê |
|---|---|---|
| **Muitos inimigos fracos** | Demolidor · Chumbo · Enxame | Área e supressão |
| **Um chefe** | Execução · Tiro Certeiro · Estocada | Dano concentrado |
| **Sobreviver no 07** | Inabalável · Dança · Frieza | Não ser tocado |
| **Jogar com a equipa** | Pressão · Guarda · Invasão | Controlo |

---

## Ligações

- [[Como funcionam as Árvores]] — regras, orçamento, respec
- [[Estilos de Luta]] — recurso, habilidades base, maestria
- [[Árvore de cada Raça]] · [[Árvore de Poder de Implantes]]
- [[Mecânicas de Combate]] · [[Armas]] · [[Atributos]]

---

## Decisões por fechar

- [ ] Um nó IV gasta o recurso **todo** ou o custo indicado?
- [ ] A maestria sobe com **contratos** (como escrito) ou também com combate de arena?
- [ ] Trocar de estilo **devolve** os pontos de Classe ou guarda-os por estilo?
- [ ] *Muralha* (Bruto) e *Cerca* (Lança) são zonas fixas ou seguem o personagem?
- [ ] *Enxame* e *Coro de Um* (Riftborn) partilham o mesmo limite de invocações?
