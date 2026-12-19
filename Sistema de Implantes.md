---
status: rascunho
tags:
  - chromehaven
  - implantes
  - sistema
atualizado: 2026-12-15
---

# Sistema de Implantes

> *"Não compras um braço. Alugas um braço — e o corpo cobra a renda todos os dias."*
> — técnico da Oficina, N4

> **O que é isto:** a camada física do personagem. Define **o que é um implante**, as **cinco peças** que o descrevem, **onde cabe**, **como se instala** e **o que custa manter**. O catálogo está em [[Lista de Implantes]]; o orçamento do corpo em [[Resistência a Implantes]]; a fatura em [[Cyberpsicose]]; a progressão em [[Árvore de Poder de Implantes]].

---

## As cinco peças

Todo o implante do jogo é descrito por cinco números. Se faltar um, o item não está pronto.

| Peça | Pergunta que responde | Onde vive |
|---|---|---|
| **Zona** | Onde entra no corpo | 7 zonas (ver abaixo) |
| **Poder** (I–V) | Quanto faz | tabela seguinte |
| **Tolerância** | Quanto corpo gasta | [[Resistência a Implantes]] |
| **Chrome** | Quanto custa por dia | economia do hub |
| **Cibernética** (CIB) | Quem consegue ligá-lo | [[Atributos]] |

> [!tip] A regra que segura tudo
> Um implante **não é equipamento de raridade**. Não há "lendário" que faça tudo: há um aparelho com um custo fixo de corpo e de Chrome. Quanto mais alto o Poder, mais caro é **estar vivo** com ele.

---

## Poder (I–V)

O Poder é **do item**, não do jogador. Compra-se, rouba-se, encontra-se — e nunca sobe com o nível.

| Poder | Nome | CIB mín. | Tolerância | Chrome/dia | Preço base | Efeito |
|---|---|---|---|---|---|---|
| **I** | Civil | — | 5 | 0,2 | 400 | +5% a +8%, sempre passivo |
| **II** | Profissional | 20 | 10 | 0,4 | 1 200 | passivo forte ou ativa curta |
| **III** | Militar | 35 | 18 | 0,7 | 4 000 | ativa com dano |
| **IV** | Experimental | 45 | 28 | 1,0 | 12 000 | ativa com área ou regra pequena |
| **V** | Protótipo | 55 | 40 | 1,5 | 40 000 | muda uma regra do jogo |

- **Militar exige mais do que CIB:** Poder III+ pede **VON 25** — o corpo aguenta, a cabeça é que decide.
- **Preços em Chrome, escala de proposta.** A economia do hub ainda não está fechada; o que importa é a **proporção** (1 : 3 : 10 : 30 : 100). Ver [[Progressão e Níveis]].
- **Poder V não se compra em loja.** É loot de Ato III ou da Cidade Grande; os Corretores vendem-no a troco de favores, não de dinheiro.

---

## Zonas e slots

São **6 zonas** e **7 slots** — os braços são uma zona com dois slots (esquerdo e direito), como no [[Inventário e Habilidades]].

| Zona | Slots | O que aceita | Nota |
|---|---|---|---|
| **Cabeça** | 1 | interface neural, chip, memória externa | o slot que decide a build mental |
| **Olhos** | 1 | óptica, mira, gravador | habilita armas smart-link |
| **Braços** | 2 | prótese, garras, canhão, escudo | dois slots: esquerdo e direito |
| **Coluna** | 1 | reforço, espinha de dados, reator | o slot mais caro em tolerância |
| **Pele** | 1 | subdérmica, camuflagem, isolamento | não acumula com armadura pesada |
| **Pernas** | 1 | tendões, saltos, pés magnéticos | mobilidade e fuga |

**Slots base: 7.** A raça acrescenta:

| Raça | Extra | Total |
|---|---|---|
| [[Synth-kin]] | +2 | **9** |
| [[Chrome-Blood]] | +1 | **8** |
| [[Humanos]] | +1 | **8** |
| [[Riftborn]] | — | 7 |
| [[Hollowed]] | — | 7 |
| [[Pureblood]] | — (só bio-enxertos) | 7 *bio* |

> Os slots extra aparecem no inventário como caixas vazias com `+` e a etiqueta *extra* — ver [[Inventário e Habilidades]].

---

## Requisitos

| Requisito | Efeito se falhar |
|---|---|
| **CIB mín. do Poder** | A clínica recusa instalar. No mercado negro instala, mas o implante fica **inerte**: gasta tolerância e Chrome e não faz nada. |
| **VON 25** (Poder III+) | Recusa legal; no mercado negro instala com **+10% de cyberpsicose por ativação**. |
| **Registo** (compra legal) | Sem registo, o Consórcio não vende — e regista a tentativa. |
| **Zona livre** | Não podes ter dois implantes na mesma zona, salvo regra explícita (Poder V). |

> **A regra do corpo:** recusar por atributo mostra sempre o número. *"CIB 35"* — nunca *"bloqueado"*.

---

## Instalar, remover, trocar

| Operação | Onde | Custo | Tempo | Risco |
|---|---|---|---|---|
| **Instalar (legal)** | Clínica do 07 · Consórcio | 10% do preço | 1 dia por Poder | nenhum |
| **Instalar (oficina)** | Oficina · Frente Sem Nome | 5% do preço | horas | 8% de **defeito** |
| **Instalar (matadouro)** | Os Coletores | 0 | 1 hora | 20% de defeito · sem garantia |
| **Remover** | Oficina ou clínica | 10% do preço | 1 dia | devolve **70%** do valor, não 100% |
| **Trocar de implante na mesma zona** | qualquer oficina | 5% | imediato | o implante antigo sai inteiro |

**Defeitos** (só em instalação barata — 1d3):

| Defeito | Efeito |
|---|---|
| **Ruído** | O implante falha 1× por combate durante 2 s. |
| **Atraso** | A ativa responde 0,3 s depois. |
| **Dor** | +10% de cyberpsicose acumulada; −5% stamina máxima. |

- Sair de um implante **devolve a tolerância na hora**. O que não volta é o Chrome gasto.
- **Remoção forçada** (arrancar à pressa, no meio de um contrato): 1 dia de **Ferida** (−20% vida máxima) e +15% de cyberpsicose.
- **Pureblood:** nem entra na tabela. Só [[Lista de Implantes#Bio-enxertos|bio-enxertos]], por cirurgia da Casa Voss ou da Igreja.

---

## Potência

O implante faz o que faz; a **CIB** decide *quanto*.

```text
Efeito final = base × (1 + CIB × 0,005) + bónus de nós
```

- **Cada 10 de CIB = +5%** no efeito do implante (ver [[Atributos]]).
- Exemplo: *Canhão de Antebraço* (35 de dano) com CIB 50 → `35 × 1,25 = 44`.
- **Nós da [[Árvore de Poder de Implantes]]** somam por cima, em percentagem plana.
- **Traits** como *Ciberempatia* (+15% de potência) entram **depois** da CIB.

> A potência só se aplica a **efeitos do implante**. Armas empunhadas continuam a usar o atributo delas.

---

## Manutenção (Chrome)

Um implante **come**. É a diferença entre um braço e uma prótese: o braço é teu, a prótese tem contrato.

| Poder | Chrome/dia |
|---|---|
| I | 0,2 |
| II | 0,4 |
| III | 0,7 |
| IV | 1,0 |
| V | 1,5 |

- **Exemplo:** 2×III + 3×II + 2×I = `1,4 + 1,2 + 0,4 = 3,0 doses/dia`.
- A barra de Chrome é `20 + CIB × 0,4` (≈ 20 a 60 doses) e **recarrega no hub** — ver [[Mecânicas de Combate]].
- **Reduções:** [[Humanos]] −15%, *Orçamento Apertado* −15%, *Sangue de Chrome* −20% (Chrome-Blood). Somam, com teto de −50%.
- **Bio-enxertos** não gastam Chrome: é carne.

### Falha de pagamento

| Tempo sem Chrome | O que acontece |
|---|---|
| **1 dia** | O implante **desliga**: sem bónus, sem ativa. A tolerância continua ocupada. |
| **3 dias** | **Rejeição**: −15% vida máxima, +25% cyberpsicose, tremor permanente até pagar. |
| **7 dias** | O corpo começa a **expulsar**: cirurgia de emergência ou perdes o implante e 15 de tolerância durante um mês. |

> [!warning] A conta que o jogador sente
> Um corpo cheio de metal não é mais forte: é **mais caro**. Quanto mais Poder, mais contratos precisas de fazer só para continuar a ser quem és.

---

## De onde vêm

| Fornecedor | O que vende | Preço | Porta |
|---|---|---|---|
| **Consórcio Meridian** | tudo até Poder IV, legal, com garantia | ×1,3 | Registo de cidadão |
| **Garras do 07** | I–III roubados, sem papéis | ×0,8 | nenhuma |
| **Os Coletores** | II–IV usados, órgãos, sem perguntas | ×0,7 | reputação 20 |
| **Frente Sem Nome** | firmware aberto, implantes *jailbroken* | ×0,9 | reputação 20 |
| **Os Coristas** | tecnologia de Fenda (*Coro*, *Olho do Estático*, *Salto de Fenda*) | **troca** | reputação 30 |
| **Casa Voss** | bio-enxertos de linhagem | ×1,2 | Pureblood ou reputação |
| **Igreja da Carne** | não vende: remove, cura e desintoxica | — | fé ou desespero |

- **Usado:** −30% no preço, **+25% de tolerância**, 20% de defeito.
- **Jailbroken:** desbloqueia um implante acima do teu CIB, mas **+25% de vulnerabilidade a hacking** e +10% de cyberpsicose por ativação.
- **Contrabando:** a mesma peça sem registo dá **crimes** se a polícia do N0 te revistar — ver [[Facções]].

---

## Como se joga contra

| Contra-ataque | Quem usa | Efeito nos implantes |
|---|---|---|
| **EMP** | Técnico, Consórcio, drones | Desliga implantes 2–4 s; Pureblood é imune |
| **Hacking** | Frente, Técnico, Coletores | Vira a tua ativa contra ti, ou desliga-a |
| **Dano elétrico** | armas de choque | +25% em Synth-kin; +20% em Chrome-Blood |
| **Sobrecarga** | qualquer um com barra a 100% | O implante age sozinho — ver [[Cyberpsicose]] |
| **Chrome** | a economia | Sem doses, o corpo é só carne |

---

## Na UI

- **Grelha de slots** com 7 caixas + extras da raça; zonas vazias mostram o ícone da zona em cinza.
- **Tooltip:** nome · Poder · zona · efeito · CIB mín. · tolerância · Chrome/dia · preço.
- **Barra de tolerância** sempre visível no ecrã de implantes: `84 / 100`.
- **Avisos** (âmbar, nunca vermelho de erro): *"Acima da tolerância: +12% cyberpsicose"*, *"Este implante exige CIB 35"*, *"Falha de Chrome em 2 dias"*.
- **Ação:** `INSTALAR` · `REMOVER` · `SUBSTITUIR` (hold 0,8 s nas duas últimas).

---

## Implementação

- **Servidor manda.** O cliente desenha slots; o servidor valida CIB, zona, tolerância e Chrome.
- Uma tabela de itens com ids estáveis:

```text
impl.cabeca.cortex.3
impl.olhos.optica_militar.2
impl.braco.canhão.3
```

- Campos: `id`, `zone`, `tier`, `name`, `effect`, `ciB`, `von`, `tolerance`, `upkeep`, `price`, `source`, `active`.
- Estado do jogador: `implants[zone] = id`, `toleranceUsed`, `toleranceMax`, `upkeepDue`.
- Eventos: `ImplantsChanged`, `ImplantFailed`, `ToleranceWarning`.
- **Nunca** calcular potência no cliente: CIB, traits e nós mudam a qualquer momento.

---

## Erros a evitar

1. **Implante como cosmético caro.** Se não muda uma conta, é um fato.
2. **Poder V na loja.** O topo é história, não prateleira.
3. **Tolerância escondida.** O jogador tem de ver a barra antes de comprar.
4. **Implante que substitui um estilo.** O metal melhora o que tens; não te dá a identidade de outro.
5. **Sem contrapartida.** Todo o Poder III+ tem custo de Chrome, tolerância ou risco.

---

## Ligações

- [[Lista de Implantes]] — o catálogo completo, por zona e por Poder
- [[Resistência a Implantes]] — o orçamento do corpo
- [[Cyberpsicose]] — o que acontece quando o orçamento estoura
- [[Árvore de Poder de Implantes]] — os 12 nós que ligam zonas
- [[Atributos]] · [[Mecânicas de Combate]] · [[Inventário e Habilidades]] · [[Progressão e Níveis]]
- [[Facções]] — quem vende o quê

---

## Decisões por fechar

- [ ] A tabela de **preços** (400 / 1 200 / 4 000 / 12 000 / 40 000) é a economia final ou só proporção?
- [ ] **7 zonas** ou 6 (braços como um só slot com dois sub-slots)?
- [ ] A **tolerância** é 100 fixo por raça ou sobe com o nível?
- [ ] Implante **inerte** (CIB insuficiente) gasta tolerância — ou é recusado na hora?
- [ ] **Poder V** só no Ato III ou também como recompensa da Cidade Grande?
- [ ] O **Chrome diário** corre em tempo real, por contrato ou por descanso no hub?
