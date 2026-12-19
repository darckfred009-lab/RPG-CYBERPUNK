---
status: rascunho
tags:
  - chromehaven
  - combate
  - armas
atualizado: 2026-12-14
---

# Armas

> *"Uma faca é uma opinião. Uma marreta é um argumento."*
> — instrutor do Setor 07

Em Chromehaven uma arma não é um item de raridade colorida: é **uma escolha de atributo**. Cada família puxa por um dos seis atributos e comporta-se de forma diferente.

---

## Anatomia de uma arma

| Propriedade | O que é |
|---|---|
| **Tipo** | Impacto · Corte/perfuração · Fogo · Tecnológica |
| **Atributo de dano** | FOR · DES · CIB (ver tabela abaixo) |
| **Dano** | Dano base por golpe (ou por tiro) |
| **Ritmo** | Golpes/tiros por segundo |
| **Alcance** | Distância efetiva em metros |
| **Mãos** | 1 mão · 2 mãos · escudo (off-hand) |
| **Requisitos** | Atributo mínimo e/ou nível |
| **Integração** | Analógica · **Smart-link** (só armas de fogo) |
| **Mods** | 2 espaços |

### Tipo → Atributo

| Tipo | Exemplos | Atributo de dano | Observação |
|---|---|---|---|
| **Impacto** | martelo, marreta, bastão, punho, escudo | **FOR** | Quebra armadura, atordoa |
| **Corte e perfuração** | faca, espada, lança, garras | **DES** | Sangramento, alcance, desvio |
| **Fogo** | pistola, revólver, espingarda, sniper | **DES** (analógica) · **DES + CIB ÷ 2** (smart-link) | Dano fixo por tier; DES dá precisão/cadência |
| **Tecnológica** | drone, arma de choque, plasma | **CIB** | Sofre EMP; ignora parte da armadura |

### Fórmula de dano

```
Dano por golpe = Dano da arma × (1 + Atributo × escala) × modificadores
```

| Tipo de arma | Escala |
|---|---|
| Impacto (normal) | FOR × 0,010 |
| Impacto (pesada) | FOR × 0,015 |
| Corte/perfuração (normal) | DES × 0,010 |
| Corte/perfuração (grande) | DES × 0,012 |
| Tecnológica | CIB × 0,012 |
| Fogo | **fixo por tier** — DES entra na precisão e na cadência; CIB na precisão se smart-link |

*Modificadores* = crítico, fraqueza, traits, buffs, armadura do alvo.

---

## Armas de Impacto (FOR)

| Arma | Tier | Dano | Ritmo | Alcance | Requisitos | Especial |
|---|---|---|---|---|---|---|
| **Bastão de choque** | Comum | 20 | 1,4/s | 2,0 m | — | +10% atordoamento |
| **Marreta curta** ★ | Comum | 30 | 0,8/s | 2,0 m | — | +20% quebra de armadura |
| **Marreta pesada** | Incomum | 42 | 0,55/s | 2,2 m | FOR 30 | Golpe cheio atordoa 1 s |
| **Escudo de brecha** | Incomum | 16 | 0,9/s | 1,8 m | FOR 25 | Bloqueio +30% (off-hand) |
| **Punho hidráulico** | Raro | 34 | 0,9/s | 1,6 m | FOR 25 · CIB 25 | Implante de braço |
| **Martelo sísmico** | Épico | 58 | 0,45/s | 2,5 m | FOR 40 | Onda de choque em cone (30% dano) |

---

## Armas de Corte e Perfuração (DES)

| Arma | Tier | Dano | Ritmo | Alcance | Requisitos | Especial |
|---|---|---|---|---|---|---|
| **Faca de combate** ★ | Comum | 18 | 1,7/s | 1,5 m | — | Sangramento leve (2/s, 3 s) |
| **Lança curta** ★ | Comum | 24 | 1,0/s | 2,8 m | — | +15% perfuração de armadura |
| **Espada curta** | Incomum | 26 | 1,2/s | 1,8 m | DES 20 | +10% velocidade de ataque |
| **Garras retráteis** | Raro | 28 | 1,5/s | 1,4 m | DES 25 · CIB 20 | Implante; sangramento garantido |
| **Espada longa** | Raro | 38 | 0,9/s | 2,2 m | FOR 25 · DES 30 | Aparar melhor (+10%) |
| **Fio monomolecular** | Épico | 44 | 1,1/s | 1,9 m | DES 40 | Ignora 50% da armadura |
| **Montante** | Épico | 54 | 0,6/s | 2,5 m | FOR 30 · DES 35 | Golpe varre até 3 alvos |

---

## Armas de Fogo

| Arma | Tier | Dano | Ritmo | Alcance | Requisitos | Integração / Especial |
|---|---|---|---|---|---|---|
| **Pistola analógica** ★ | Comum | 20 | 1,0/s | 25 m | — | Analógica — só DES |
| **Revólver** | Incomum | 34 | 0,7/s | 22 m | DES 20 | Analógica · +20% atordoamento |
| **Espingarda** | Raro | 46 (perto) | 0,8/s | 12 m | FOR 25 · DES 25 | Analógica · dano cai com a distância |
| **SMG smart** | Raro | 11 | 8/s | 20 m | DES 25 · CIB 20 | Smart-link (DES + CIB ÷ 2) |
| **Rifle de assalto smart** | Épico | 22 | 4/s | 40 m | DES 30 · CIB 25 | Smart-link · rajadas de 3 |
| **Sniper** | Épico | 90 | 0,4/s | 80 m | DES 35 | Smart-link **opcional** · mira estável |
| **Metralhadora** | Épico | 18 | 10/s | 35 m | FOR 30 · DES 25 | Analógica · mobilidade −20% |

> **Smart-link** exige **implante ótico + CIB 20**. Sem isso, a arma dispara como analógica (perde a metade de CIB). Munição é infinita na v1 — recarregar consome tempo e stamina.

---

## Armas Tecnológicas (CIB)

| Arma | Tier | Dano | Ritmo | Alcance | Requisitos | Especial |
|---|---|---|---|---|---|---|
| **Drone de bolso** ★ | Comum | 10 | 1,2/s | 15 m | CIB 15 | Drone ligeiro; distrai o alvo |
| **Arma de choque** | Incomum | 22 | 1,0/s | 6 m | CIB 20 | Atordoa 0,8 s |
| **Lâmina de plasma** | Raro | 36 | 1,0/s | 2,0 m | CIB 30 · DES 25 | Ignora 30% armadura; sofre EMP |
| **Emissor de Ruído** | Épico | 30 | 0,8/s | 8 m (cone) | CIB 35 | Aplica **Ruído** (debuff) |
| **Canhão de ombro** | Épico | 55 | 0,5/s | 30 m | CIB 40 | Ocupa slot de costas; 2 cargas |

★ = arma inicial de um dos cinco [[Estilos de Luta|Estilos Iniciais]].

---

## Armaduras

| Tipo | Redução de dano | Custo |
|---|---|---|
| **Leve** (kevlar, casaco blindado) | 10% | — |
| **Média** (placas, colete) | 20% | −5% Destreza |
| **Pesada** (exo, placa completa) | 30% | −10% Destreza · FOR 30 |

A **penetração de armadura** (FOR em impacto, DES na lança, CIB em tecnologia) reduz a percentagem de redução antes de a aplicar. O **Ruído** e o **EMP** anulam armaduras eletrónicas.

---

## Mods (2 espaços por arma)

| Mod | Efeito |
|---|---|
| **Mira smart** | Converte uma arma de fogo analógica em smart-link (exige CIB 20) |
| **Fio serrado** | +50% de sangramento causado por corte |
| **Contrapeso** | −20% custo de stamina de golpes pesados |
| **Silenciador** | +15% furtividade ao disparar |
| **Carregador estendido** | +50% de munição antes de recarregar |
| **Empunhadura** | +10% cadência |
| **Blindagem de cabo** | −50% chance de desarme |

Mods são comprados no 07 ou dados por facções. Trocar de mod não destrói o anterior.

---

## Tiers e aquisição

| Tier | Onde se encontra | Nível típico |
|---|---|---|
| **Comum** | Loja do 07, contrato inicial, arma inicial | 1+ |
| **Incomum** | Contratos comuns, facções | 8+ |
| **Raro** | Contratos perigosos, arena, Dr. Lim | 20+ |
| **Épico** | Corrida, facções (Aliado), contratos de elite | 35+ |
| **Lendário** | Cidade Grande (51–100) | 50+ |

- **Armas iniciais** são grátis e ficam para sempre no inventário.
- Armas **roubadas/apanhadas** de inimigos dão 1 arma por contrato no máximo.

---

## Armas e raças

| Raça | Interação |
|---|---|
| **Humanos** | Sem restrições — +1 slot, −15% upkeep |
| **Chrome-Blood** | +10% dano com implantes de braço/coluna (punho hidráulico, garras, canhão de ombro) |
| **Pureblood** | **Não pode usar armas-implante** (punho, garras, canhão) nem smart-link; bio-enxertos substituem (ex.: garra óssea) |
| **Synth-kin** | +2 slots de implante; armas tecnológicas e smart-link naturais |
| **Hollowed** | Pode usar qualquer arma; −30% cura aplica-se igual |
| **Riftborn** | Sem restrição; *Rasgo* reposiciona para alcance ideal |

---

## Ligações

- [[Atributos]] · [[Estilos de Luta]] · [[Mecânicas de Combate]]
- [[Lista de Raça]] · [[Sistema de Implantes]] · [[Criação de Personagem]]
- [[Árvore de Classe de Luta]]

---

## Decisões por fechar

- [ ] Armas de fogo devem escalar dano com DES (ex.: 0,006) ou ficar fixas por tier?
- [ ] Munição infinita na v1 (como escrito) ou limitada por contrato?
- [ ] Escudo ocupa as duas mãos ou o slot de arma secundária?
- [ ] Armas Lendárias existem na Cidade Grande ou são só os 5 estilos?
