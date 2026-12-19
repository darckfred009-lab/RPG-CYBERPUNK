---
status: rascunho
tags:
  - chromehaven
  - habilidades
  - arvores
atualizado: 2026-12-15
---

# Como funcionam as Árvores

> *"Ninguém nasce com um dom. Nasce com uma dívida e três formas de a pagar."*

> **O que é isto:** a regra comum às três árvores do personagem — **Raça**, **Classe** e **Implantes**. Define quantos pontos existem, como se ganham, o que um nó pode custar e o que nunca pode fazer. Os nós concretos estão em [[Árvore de cada Raça]], [[Árvore de Classe de Luta]] e [[Árvore de Poder de Implantes]].

---

## As três árvores

| Árvore | Pontos | De onde vêm | Quantos | Ritmo |
|---|---|---|---|---|
| **Raça** | Pontos de Árvore | Nível 4, 8, 12 … 48 | **12** | 1 a cada 4 níveis |
| **Classe** | Pontos de Classe | Maestria do estilo (1–12) | **12** por estilo | 1 a cada 3 contratos com o estilo |
| **Implantes** | Pontos de Núcleo | CIB e implantes de Poder alto | **12** | Ao construir o corpo |

- Cada árvore tem **3 ramos × 4 nós = 12 nós**.
- **1 nó = 1 ponto.** Não há nós de meio ponto.
- Um nó compra-se **uma vez**. Não há ranks.
- As três árvores são **independentes**: pontos de Raça não compram Classe, e vice-versa.

> [!tip] Porque é que são três e não uma
> Porque respondem a três perguntas diferentes. **Raça** é *o que tu és*. **Classe** é *o que tu treinaste*. **Implantes** é *o que tu compraste*. Se tudo coubesse numa árvore, a build seria sempre a mesma ordem.

---

## Anatomia de um nó

```
NOME DO NÓ                                    [tipo]
Ramo · posição I–IV
Efeito: uma frase, com números.
Requisito: atributo, reputação ou outro nó.
Custo: 1 ponto (+ Chrome, se for ativa).
```

| Campo | Regra |
|---|---|
| **Nome** | Duas palavras, no máximo. Tem de se poder dizer em voz alta. |
| **Tipo** | `Passivo` · `Ativa` (ganha botão/uso) · `Regra` (muda uma regra do jogo) |
| **Efeito** | Uma frase. Se precisa de duas, o nó está a fazer demasiado. |
| **Requisito** | Só **atributo mínimo** (ex.: VON 35) ou **nó anterior do mesmo ramo**. Nunca outro ramo. |
| **Custo** | 1 ponto. Nós de topo podem custar +Chrome por uso, nunca mais pontos. |

---

## As sete regras

1. **Ordem obrigatória no ramo.** I → II → III → IV. Não se salta para o nó bom.
2. **Ramos não se cruzam.** O ramo IV de um ramo nunca exige o ramo de outro.
3. **Sem nós de imposto.** Nada de "+1% dano" para encher espaço. Se o nó não muda uma decisão, não existe.
4. **Nó IV muda uma regra.** O topo de cada ramo é uma *exceção* às regras de combate — e quase sempre cobra algo.
5. **Tudo o que sobe tem tecto.** Percentagens somam-se, mas o total de uma árvore não passa de **+45%** numa única estatística.
6. **Nenhuma árvore dá uma habilidade base.** As habilidades base vêm do estilo e da raça; a árvore só as melhora ou acrescenta uma.
7. **Requisito falhado mostra o número.** Nunca "bloqueado" sem explicação: *"VON 35"*.

---

## Orçamento por posição

| Posição | Poder | Exemplo |
|---|---|---|
| **I** | +6% a +10%, sem custo | +8% dano com armas de corte |
| **II** | +10% a +15%, ou ativa curta | Recupera 10% de stamina ao aparar |
| **III** | +15% a +20% **com condição** | +20% dano contra alvos a sangrar |
| **IV** | Muda uma regra, **com troca** | A esquiva atravessa inimigos, mas custa o dobro |

> A coluna "com troca" é a que separa uma árvore de uma lista de buffs. Se o nó IV não tiver um custo escrito, ainda não está pronto.

---

## Requisitos (gates)

| Requisito | Onde aparece |
|---|---|
| **Atributo** | Nós III e IV (ex.: *Coração Limpo* exige DES 40) |
| **Nível** | Só indirectamente: os pontos chegam por nível |
| **Reputação** | Nós de raça ligados a facções (ex.: Coristas 50) |
| **Implante instalado** | Nós de implante que dependem de uma zona |
| **Nada** | Nós I — o primeiro nó de cada ramo está sempre aberto |

---

## Reespecialização

| O quê | Custo | Onde |
|---|---|---|
| **Árvore de Raça** | 500 Chrome + 20 por ponto devolvido (1.º grátis até nível 10) | Clínica do 07 (Dr. Lim) |
| **Árvore de Classe** | Custo médio por ponto, tabela do instrutor | Instrutor do hub |
| **Árvore de Implantes** | Desmontar o implante devolve o ponto; o Chrome **não** volta | Oficina |

- A reespecialização é **total por árvore**, não por nó.
- Trocar de **estilo** não apaga a maestria: os pontos de Classe de cada estilo ficam guardados.
- Um nó devolvido nunca deixa a árvore num estado inválido — a UI recusa o respec que quebre a ordem dos ramos.

---

## Como as árvores falam com o resto

| Sistema | Relação |
|---|---|
| **[[Traits]]** | Passivas fixas da Atribuição. Não gastam pontos e **não duplicam** nós: se um trait dá +8% e um nó dá +8%, somam, mas o nó tem de fazer outra coisa também. |
| **[[Estilos de Luta]]** | O estilo define o recurso e as 2 habilidades base. A árvore de Classe só existe para o estilo **ativo**. |
| **[[Atributos]]** | Dão os requisitos e a escala. As árvores dão **excepções**, não números grandes. |
| **[[Sistema de Implantes]]** | A tolerância limita quantos implantes podes ter — e a árvore de Implantes só compensa se o corpo aguentar. |
| **[[Cyberpsicose]]** | Vários nós de topo **acumulam** cyberpsicose. Poder não é gratuito. |

---

## Na UI

- Sub-separador **HABILIDADES** → `ATRIBUTOS` · `RAÇA` · `CLASSE` · `IMPLANTES & TRAITS` (ver [[Inventário e Habilidades]]).
- Três colunas por árvore, quatro nós por coluna, linhas de ligação verticais.
- Estados do nó: **bloqueado** (cinza), **disponível** (contorno ciano), **aprendido** (preenchido), **sem pontos** (âmbar tracejado), **requisito falhado** (cinza + número).
- Tooltip: nome, ramo, posição, efeito, requisito, custo e `APRENDER`.
- Mobile: zoom com pinça, nós ≥ 44 px, um ramo de cada vez.

---

## Implementação

- Tudo **do servidor**: o cliente desenha, o servidor valida pontos, ordem e requisitos.
- Dados numa tabela única (`Skills.lua`), com ids estáveis:

```text
raca.hollowed.ruido.3
classe.lamina.danca.4
implante.rede.node.2
```

- Cada nó: `id`, `tree`, `branch`, `pos`, `name`, `type`, `effect`, `req`, `cost`.
- Evento `SkillsChanged` para o cliente; nunca polling.
- Validar **no servidor**: pontos disponíveis, nó anterior aprendido, requisito cumprido, nó não repetido.

---

## Erros a evitar

1. **Árvore que se joga sozinha.** Se a ordem certa é sempre a mesma, não é uma escolha — é uma lista de compras.
2. **Nó que só existe para chegar ao IV.** Se ninguém o queria, corta-se e o ramo passa a ter três nós.
3. **Bónus escondido.** "×1,07" não se sente. "+1 alvo" sente-se.
4. **Poder sem preço.** Todo o nó III e IV tem custo, requisito ou trade-off.
5. **Árvore que anula o estilo.** Um nó de raça nunca deve dar a habilidade que define outro estilo.

---

## Ligações

- [[Árvore de cada Raça]] — os 72 nós das seis raças
- [[Árvore de Classe de Luta]] — os 60 nós dos cinco estilos
- [[Árvore de Poder de Implantes]] — o que o corpo compra
- [[Progressão e Níveis]] · [[Atributos]] · [[Estilos de Luta]] · [[Traits]]
- [[Inventário e Habilidades]] · [[Criação de Personagem]]

---

## Decisões por fechar

- [ ] Um nó IV pode ser **aprendido sem** os três anteriores, pagando 2 pontos?
- [ ] Os 12 pontos de Classe são por estilo (12 × 5 = 60 no total) ou há um tecto global?
- [ ] O respec de raça devolve **todos** os pontos ou permite devolver um ramo?
- [ ] Há nós **exclusivos entre si** dentro do mesmo ramo (escolher A ou B)?
- [ ] A árvore de Implantes perde pontos quando se **desinstala** um implante de Poder alto?
