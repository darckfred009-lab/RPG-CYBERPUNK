---
status: rascunho
tags:
  - chromehaven
  - implantes
  - sistema
atualizado: 2026-12-15
---

# Resistência a Implantes

> *"O corpo não é teu. É arrendado — e o senhorio é a biologia."*
> — Dr. Lim, A Retífica

> **O que é isto:** a **tolerância** — o orçamento de corpo que cada personagem tem para gastar em metal. Diz quantos implantes cabem, o que os faz caber e o que acontece quando não cabem. As regras de instalação estão em [[Sistema de Implantes]]; o catálogo em [[Lista de Implantes]]; a fatura em [[Cyberpsicose]].

---

## O que é (e o que não é)

- **É um orçamento.** Cada implante custa uma quantidade fixa de tolerância, definida pelo **Poder**. Não é uma barra que enche com o tempo: é uma conta que se soma.
- **Não é armadura.** A tolerância não reduz dano; reduz o que o corpo aceita.
- **Não é vida.** Chegar ao limite não mata: torna cada ativação numa aposta.
- **É o único número do jogo que o jogador deve ver *antes* de comprar.** Se a barra estiver escondida, o sistema falhou.

> [!tip] A imagem certa
> Pensa num **contrato de arrendamento**: a tolerância é a área da casa, cada implante é um móvel e a cyberpsicose é o que acontece quando metes mobília a mais e a porta deixa de fechar.

---

## Capacidade base

**Tolerância base = 100.** A raça multiplica — nunca o Poder do implante.

| Raça | Multiplicador | Capacidade | O que isso significa |
|---|---|---|---|
| [[Humanos]] | 100% | **100** | o corpo padrão; 7 slots, mix de Poderes |
| [[Chrome-Blood]] | 125% | **125** | mais espaço, mas a barra enche como se fossem 100 |
| [[Pureblood]] | 0% | **0** | só bio-enxertos; nenhum metal |
| [[Synth-kin]] | 150% | **150** | 9 slots; o corpo de metal do jogo |
| [[Hollowed]] | 75% | **75** | o corpo já não aceita bem o metal |
| [[Riftborn]] | 100% | **100** | normal — mas o Ruído cobra por outro lado |

> **Chrome-Blood:** a tolerância é 125, mas o **teto** de cyberpsicose conta como 100 (`125 × 0,8`). Ou seja: mais peças, o mesmo espaço real. Ver [[Cyberpsicose]].

---

## Custo por Poder

| Poder | Tolerância | Exemplo |
|---|---|---|
| **I** | 5 | óptica civil, subdérmica leve |
| **II** | 10 | óptica militar, garras, espinha de dados |
| **III** | 18 | canhão de antebraço, reator, isolamento |
| **IV** | 28 | coro, espinha de titânio, segunda pele |
| **V** | 40 | segunda consciência, braço fantasma |

- **Modificadores** (aplicam-se ao custo **do item**, não ao total): **usado** +25% · **adaptação** −10% · **jailbroken** +2.
- Arredonda **para baixo**, mínimo **1**.

---

## Quanto cabe

| Corpo | Slots | Composição | Usado | Capacidade | Margem |
|---|---|---|---|---|---|
| Humano | 8 | 2×III · 3×II · 2×I | 76 | 100 | **+24** |
| Chrome-Blood | 8 | 1×IV · 2×III · 3×II | 94 | 125 (conta 100) | **−6** |
| Synth-kin | 9 | 4×III · 3×II · 2×I | 112 | 150 | **+38** |
| Hollowed | 7 | 2×III · 2×II · 2×I | 66 | 75 | **+9** |
| Riftborn | 7 | 3×III · 2×II | 74 | 100 | **+26** |
| Pureblood | 7 bio | 8 bio-enxertos | 0 | 0 | **0** |

> O Chrome-Blood da tabela está **6 acima** — e é o exemplo perfeito da raça: cabe tudo, mas a barra já está a subir antes de o combate começar.

---

## O que aumenta a tolerância

A tolerância **não sobe com o nível**. Sobe com decisões — e pouco.

| Fonte | Ganho | Custo / condição |
|---|---|---|
| **Adaptação** | −10% no custo **desse** implante | 7 dias de jogo com ele instalado |
| Trait **Pele de Chrome** | +12% da base | −10% cura recebida |
| Nó **Corpo Novo** (árvore de Implantes) | −15% no total usado | CIB 50 |
| **Espinha de Titânio** (Poder IV) | +15 | custa 28 para dar 15 |
| **Inibidor** (consumível) | +20 durante 1 h | −20 VON enquanto durar |
| **Bio-enxerto** | não gasta tolerância | só [[Pureblood]] |
| **Nível** | **nada** | — |

> **Adaptação** é a válvula de escape do sistema: quem fica com o mesmo braço durante uma semana paga menos por ele. É a diferença entre um corpo montado à pressa e um corpo que aprendeu.

---

## O que a reduz

| Fonte | Efeito |
|---|---|
| **Implante usado** | +25% no custo do item |
| **Jailbroken** | +2 de custo |
| **Cicatriz de Sobrecarga** | −3 por cada 100% de cyberpsicose (até −15) |
| **Rejeição** | −15 durante um mês, até cirurgia de reparação |
| **Cirurgia barata** | 10% de chance de +3 permanente ("tecido morto") |
| **Remoção forçada** | +3 durante uma semana |

> As cicatrizes são a razão pela qual **empilhar implantes e estourar a barra** não é uma estratégia gratuita: o corpo aprende a recusar.

---

## Excesso

Quando `usado > capacidade`, a **margem fica negativa**. Não é um muro: é uma inclinação.

| Excesso | Nome | Efeito |
|---|---|---|
| **1–10** | **Aperto** | +5% de cyberpsicose por dia de jogo; sem penalização em combate |
| **11–25** | **Febre** | −5 CIB efetiva; +1 dose/dia de Chrome; veias visíveis |
| **26–50** | **Rejeição** | 5% de falha por ativação; −10% vida máxima; NPCs reparam |
| **51+** | **Expulsão** | Um implante desliga por combate (sorteado); cirurgia urgente ou perde-o |

- **Em combate**, o excesso não drena vida: cobra em **falhas**. Um implante que falha no momento certo ganha o combate ao adversário.
- **A UI avisa antes:** a barra fica âmbar aos 90% e magenta ao passar de 100%.

---

## Rejeição (o relógio)

A rejeição é **do corpo contra o metal**, não da carteira contra o Chrome. Os dois prazos existem e são diferentes.

| Dia | Estádio | Efeito |
|---|---|---|
| **1** | **Tremor** | −5% precisão; a mão dominante treme |
| **3** | **Febre** | +10 de cyberpsicose por dia; −10% stamina |
| **7** | **Rejeição** | O corpo ataca o implante: 48 h para o remover, ou perde-o e 15 de tolerância durante um mês |

- **Tratamento:** purga na clínica (800 Chrome) ou retiro de 3 dias na Igreja da Carne (−60% da barra, sem Chrome).
- **Prevenção:** não ultrapassar a capacidade por mais de 10 durante mais de 2 dias seguidos.

---

## Remover, adaptar, trocar

| Ação | Efeito na tolerância | Custo |
|---|---|---|
| **Remover na oficina** | devolve o custo **na hora** | 10% do preço; 1 dia de recuperação |
| **Remover à pressa** | devolve, mas +3 durante uma semana | grátis; +15% cyberpsicose |
| **Adaptar** | −10% no item, permanente | 7 dias |
| **Trocar na mesma zona** | o antigo sai, o novo entra | 5% do preço; imediato |
| **Reparar cicatriz** | devolve até 15 | 2 500 Chrome na clínica |

> **A tolerância não é uma barra que se enche:** é uma fatura. Remover um implante não "cura" nada — só deixa de cobrar.

---

## Interações

| Sistema | Relação |
|---|---|
| **Cybersicose** | Alimentada pelo **excesso**, não pelo usado. Um corpo cheio mas dentro do orçamento não acumula. Ver [[Cyberpsicose]]. |
| **Chrome** | A manutenção diária depende do **Poder**, não da tolerância. Ver [[Sistema de Implantes]]. |
| **EMP / hacking** | A tolerância não protege: o metal é metal. Ver [[Mecânicas de Combate]]. |
| **Cura** | [[Hollowed]] −30%, [[Synth-kin]] só em oficina, [[Pureblood]] +20% fora de combate. |
| **Árvore de Implantes** | `Corpo Novo` desconta 15% do total usado — o único nó que mexe na conta. |
| **Traits** | *Pele de Chrome* (+12%), *Orçamento Apertado* (−15% Chrome), *Corpo Emprestado* (+25% de excesso gratuito). |

---

## Na UI

- **Barra única:** `84 / 100`, com a **margem** ao lado (`+16` ou `−6` em magenta).
- **Marcas** aos 90% (âmbar) e 100% (magenta tracejado).
- **Tooltip por implante:** `Poder III · 18 de tolerância · adaptado (−2)`.
- **Aviso de compra:** *"Este implante deixa-te 6 acima da tolerância. Cyberpsicose +5%/dia."* — sempre antes do botão.
- **No ecrã de implantes**, a barra fica por cima da grelha de slots, não escondida num submenu.

---

## Implementação

```text
toleranceBase = 100 × racialMultiplier
toleranceMax  = base + traitBonus + implantBonus
toleranceUsed = Σ (tierCost × itemModifiers) × (1 − adaptação)
margem        = toleranceMax − toleranceUsed
```

- `racialMultiplier`: 1,00 · 1,25 · 0 · 1,5 · 0,75 · 1,00.
- **Só o servidor** soma: comprar, vender, adaptar e morrer mudam a conta.
- Eventos: `ToleranceChanged`, `ToleranceExceeded`, `RejectionStage`.
- **Nunca** guardar `toleranceUsed` no save como número fixo — recalcular a partir dos implantes equipados (evita saves corrompidos).

---

## Ligações

- [[Sistema de Implantes]] · [[Lista de Implantes]] · [[Cyberpsicose]]
- [[Árvore de Poder de Implantes]] · [[Atributos]] · [[Traits]]
- [[Lista de Raça]] · [[Mecânicas de Combate]] · [[Inventário e Habilidades]]

---

## Decisões por fechar

- [ ] A **tolerância** é 100 fixo (proposto) ou `80 + VIG × 0,5`?
- [ ] A **adaptação** é por implante (proposto) ou um bónus global após X dias com o corpo estável?
- [ ] **Cicatrizes** são permanentes ou sempre removíveis com Chrome?
- [ ] O **excesso** deve poder matar (Expulsão) ou só desativar?
- [ ] Os **bio-enxertos** contam para a tolerância ou ficam totalmente fora?
- [ ] **Pureblood:** 0 de tolerância é regra dura ou permite um único implante "de emergência" na história?
