---
status: rascunho
tags:
  - chromehaven
  - sistema-de-personagem
atualizado: 2026-12-14
---

# Atributos

> **Seis atributos, nenhum deles decorativo.** Cada ponto tem de mudar uma conta que o jogador consegue sentir na mão — não uma percentagem escondida num menu.

---

## Os 6 atributos

| Atributo | O que é | Combate | Exploração | Social |
|---|---|---|---|---|
| **Força** (FOR) | Potência de impacto | Dano de **armas de impacto**, quebra de armadura, atordoamento, armas pesadas | Arrombar, carregar, escalar, mover objetos | Intimidar por presença física |
| **Destreza** (DES) | Velocidade, precisão e lâminas | Dano de **armas de corte/perfuração**, velocidade, **desvio**, precisão, cadência, iniciativa | Correr, saltar, furtividade, desarmar armadilhas | Perceber ameaças, reflexos sociais |
| **Vigor** (VIG) | Resistência do corpo | Vida máxima, stamina, resistir a dano, sangramento e atordoamento | Resistir a frio, fome, gás, longas viagens | Aguardar, resistir a interrogatórios |
| **Cibernética** (CIB) | Intimidade com a máquina | Capacidade de Chrome, potência de implantes, dano de armas tecnológicas, hacking, drones | Abrir fechaduras eletrónicas, ler terminais, reparar | Negociar com tecnologia, falsificar registos |
| **Vontade** (VON) | Firmeza mental | Limiar de cyberpsicose, resistir a medo/controle, resistir ao Ruído | Aguentar o Estático, ouvir o Ruído sem quebrar | Blefar, resistir a manipulação, manter segredos |
| **Presença** (PRE) | Peso social | Intimidação em combate, liderança de aliados, preços | Barganhar, conseguir informação | Convencer, mentir, comandar, subornar |

> [!question] Porque é que Força e Destreza são atributos separados?
> Porque **um martelo e uma espada não são a mesma coisa**.
> - **Força** é **impacto**: martelos, marretas, bastões, punhos, escudos, ombradas. Dano bruto, quebra de armadura, atordoamento, carga e armas pesadas.
> - **Destreza** é **corte, perfuração e movimento**: facas, lâminas, espadas, lanças, garras — mais velocidade, desvio, precisão, cadência e iniciativa.
>
> Sem esta divisão, um espadachim e um marreleiro seriam a mesma build. Assim, um joga com **ritmo e desvio** (DES) e o outro com **peso e rutura** (FOR).

### Armas e atributo de dano

| Tipo de arma | Exemplos | Atributo de dano | Secundário |
|---|---|---|---|
| **Impacto** | martelo, marreta, bastão, punho, escudo, ombrada | **FOR** | VIG (stamina) |
| **Corte e perfuração** | faca, lâmina, espada, katana, lança, garras | **DES** | FOR (mínimo em armas grandes) |
| **Fogo** | pistola, espingarda, sniper | **DES** (ou **DES + CIB ÷ 2** com smart-link) | CIB (recarga/estabilização) |
| **Tecnológicas** | drones, armas de energia, implantes de braço | **CIB** | DES (mira) |

### Porque não há mais atributos
- **Reflexos** foi substituído por **Destreza** (cobre velocidade, desvio, precisão e armas de corte).
- **Inteligência/Sabedoria** foram divididas entre **Cibernética** (máquina) e **Vontade** (mente).
- **Carisma** é Presença.
- Mais do que seis dilui as escolhas: com seis, um jogador consegue dizer em duas frases o que é.

---

## Valores e escala

| Propriedade | Valor |
|---|---|
| **Base inicial** | 10 em cada atributo (antes de modificadores raciais) |
| **Mínimo** | 1 |
| **Soft cap** | **60** — de 61 a 80 cada ponto custa **2 pontos**; de 81 a 100 custa **3 pontos** |
| **Teto (v1)** | **100** (jogo base para no nível 50; a Cidade Grande abre os 51–100) |
| **Pontos por nível** | +1 (níveis 2–100) |
| **Respec** | Clínica do 07 · **custo fixo**: 500 Chrome + 20 por ponto devolvido (1.º grátis até ao nível 10) |

### Modificadores raciais

As estrelas de cada raça (ver [[Lista de Raça]]) traduzem-se em:

| Afinidade | Valor inicial | Custo de subida |
|---|---|---|
| ★★★★★ | +4 | −10% |
| ★★★★☆ | +2 | normal |
| ★★★☆☆ | 0 | normal |
| ★★☆☆☆ | −2 | +10% |
| ★☆☆☆☆ | −4 | +20% |

Exemplo: um Pureblood começa com **FOR 14** (10 + 4) e **CIB 6** (10 − 4). Um Riftborn começa com **DES 14** (10 + 4).

---

## Tabela de afinidades por raça

| Raça | FOR | DES | VIG | CIB | VON | PRE |
|---|---|---|---|---|---|---|
| [[Humanos]] | ★★★★☆ | ★★★★☆ | ★★★★☆ | ★★★★☆ | ★★★★☆ | ★★★★☆ |
| [[Chrome-Blood]] | ★★★☆☆ | ★★★★★ | ★★★☆☆ | ★★★★★ | ★★☆☆☆ | ★★★☆☆ |
| [[Pureblood]] | ★★★★★ | ★★★★☆ | ★★★★★ | ★☆☆☆☆ | ★★★★★ | ★★★★☆ |
| [[Synth-kin]] | ★★★★☆ | ★★★★☆ | ★★★★☆ | ★★★★★ | ★★★☆☆ | ★★★☆☆ |
| [[Hollowed]] | ★★☆☆☆ | ★★★☆☆ | ★★☆☆☆ | ★★★☆☆ | ★★★★★ | ★★☆☆☆ |
| [[Riftborn]] | ★★★☆☆ | ★★★★★ | ★★★☆☆ | ★★★☆☆ | ★★★★☆ | ★★☆☆☆ |

---

## O que cada atributo faz (fórmulas indicativas)

> Valores de **proposta** — a afinar em playtest. Nível e equipamento entram à parte.

### Força
- **Dano de armas de impacto** = dano da arma × (1 + FOR × 0,01) — armas pesadas usam FOR × 0,015.
- **Quebra de armadura** = FOR × 0,4% por golpe (armas de impacto: × 0,8%).
- **Atordoamento** = 5% + FOR × 0,1% de chance de interromper o alvo.
- **Carga** = 15 kg + FOR × 0,5 kg.
- **Agarrar / empurrar / quebrar** = teste oposto contra FOR ou VIG do alvo.
- **Uso de escudo** = FOR × 0,2% de redução de dano bloqueado.

### Destreza
- **Dano de armas de corte/perfuração** = dano da arma × (1 + DES × 0,01) — armas grandes usam DES × 0,012.
- **Velocidade de movimento** = base × (1 + DES × 0,004).
- **Desvio (esquiva)** = DES × 0,3% (máx. 25%).
- **Precisão — armas analógicas** = **DES**.
- **Precisão — armas smart-link** = **DES + CIB ÷ 2** (só com integração cibernética).
- **Cadência** = +DES × 0,2%.
- **Iniciativa** = DES × 1,5.
- **Furtividade** = DES × 0,3%.
- **Desarmar / roubar arma** = DES vs. FOR ou DES do alvo.

**Armas de fogo e integração**

| Tipo | Exemplos | Atributo de precisão | Requisito |
|---|---|---|---|
| **Analógica** | revólver, caçadeira de cano serrado, rifle antigo | **DES** | — |
| **Smart-link** | pistola militar, SMG, sniper com mira integrada | **DES + CIB ÷ 2** | Implante ótico + CIB 20 |
| **Suporte** | metralhadora, lança-granadas | **DES** (dano) | FOR 30 · DES 25 |

> Sem o implante/ligação, uma arma smart-link funciona como **analógica** (perde a metade de CIB). Isto permite builds de tiro "puro" (só DES) e builds de tiro "ligado" (DES + CIB).

### Vigor
- **Vida máxima** = 60 + VIG × 6 + nível × 4.
- **Stamina** = 50 + VIG × 3 + DES × 2.
- **Resistência a sangramento/veneno** = VIG × 0,4%.
- **Resistência a atordoamento** = VIG × 0,3%.
- **Regeneração fora de combate** = VIG × 0,1%/s.

### Cibernética
- **Capacidade de Chrome** = 20 + CIB × 0,4 doses.
- **Potência de implantes** = +CIB × 0,5% nos efeitos de implantes ativos.
- **Dano de armas tecnológicas** = dano da arma × (1 + CIB × 0,012).
- **Hacking** = CIB vs. CIB do alvo (ou CIB do implante).
- **Requisito de implantes:** militar CIB 35+ / drone CIB 30 / hacking CIB 25.

### Vontade
- **Limiar de cyberpsicose** = VON × 1,5 + CIB × 0,5 (% de tolerância) — modificado pela raça.
- **Resistência ao Ruído** = VON × 2.
- **Resistência a medo/controle** = VON × 0,3%.
- **Segredos:** VON alta desbloqueia opções de "ficar calado" em interrogatórios.

### Presença
- **Desconto em lojas** = PRE × 0,5% (máx. 25%).
- **Intimidação** = PRE vs. VON do alvo; em combate reduz a precisão do alvo em PRE × 0,05%.
- **Liderança** = aliados a 10 m recebem +PRE × 0,1% de dano.
- **Opções de diálogo:** portas sociais exigem PRE mínimo (ver [[Historia-Enredo#Voz e diálogo]]).

---

## Requisitos (gates)

| Equipamento / ação | Requisito |
|---|---|
| Armas de impacto leves (bastão, punho) | — |
| Armas de impacto pesadas (marreta, escudo, marreta grande) | FOR 30 |
| Armas de corte leves (faca, lâmina curta) | — |
| Armas de corte pesadas (espada longa) | FOR 25 · DES 30 |
| Armas de corte muito pesadas (montante) | FOR 30 · DES 35 |
| Espingardas / contenção | FOR 25 · DES 25 |
| Sniper | DES 35 |
| Implantes civis | — |
| Implantes militares | CIB 35 · VON 25 |
| Drones / armas tecnológicas | CIB 30 |
| Hacking de implantes | CIB 25 |
| Arrombar porta reforçada | FOR 25 (ou CIB 25 com kit) |
| Negociar com facção maior | PRE 30 (ou reputação) |

---

## Modificadores externos

- **Equipamento e implantes** dão bónus **planos** ao atributo (ex.: "+5 FOR") — não contam para o custo de subida nem para o teto.
- **Traits** podem dar bónus situacionais ("+10% DES em combate com lâminas").
- **Raça** define o valor inicial e o custo de subida, nunca um teto diferente.
- **Ordem de cálculo:** `Base + Raça + Equipamento + Implantes + Traits + Buffs` → aplica-se o teto efetivo de 100.

---

## Ligações

- [[Lista de Raça]] · [[Progressão e Níveis]]
- [[Criação de Personagem]] · [[Aparência (R6 + regras)]]
- [[Sistema de Implantes]] · [[Mecânicas de Combate]] · [[Estilos de Luta]] · [[Armas]]

---

## Decisões fechadas

- [x] **Teto da v1: 100** (o jogo base para no nível 50; a Cidade Grande abre 51–100).
- [x] **Soft cap 60** · 61–80 custa 2 pontos · 81–100 custa 3 pontos.
- [x] **Só por pontos** — não há atributos que subam por treino.
- [x] **Respec com custo fixo** — 500 Chrome + 20 por ponto devolvido (1.º grátis até nível 10).
- [x] **Armas de fogo:** analógicas usam só **DES**; smart-link usa **DES + CIB ÷ 2** (com implante ótico e CIB 20+).
