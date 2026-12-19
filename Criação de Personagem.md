---
status: rascunho
tags:
  - chromehaven
  - sistema-de-personagem
atualizado: 2026-12-14
---

# Criação de Personagem

> *"Não escolhes. A cidade atribui."*
> — letreiro da Estação de Registo, Setor 07

A criação é a **primeira cena do jogo** e o **tutorial do sistema de Giros**. Não há editor, não há sliders, não há barra de customização: há um botão de **girar** para cada pista, uma escolha de **estilo inicial** e um **confirmar** no fim.

---

## Menu inicial

O jogo abre num menu com o **nome do jogo** (CHROMEHAVEN) e **dois botões**:

| Botão | O que faz |
|---|---|
| **PLAY** | 1.ª vez: abre **"Inserir Nome" + "Escolhe o teu género"** e segue **direto para a criação de personagem**. Depois de criada: entra no hub (Setor 07) |
| **CUSTOMIZE** | Abre a sala de **Atribuição**: girar aparência, raça e traits livremente **antes** do primeiro PLAY |

- **CUSTOMIZE só é gratuito antes do primeiro PLAY.** Depois disso, o jogador pode continuar a girar em jogo — no hub, a pagar com Chrome.
- O menu mostra por trás uma vista lenta da cidade (chuva, néon) com o personagem em silhueta à direita.
- Se já existir personagem guardado, **PLAY** entra diretamente no hub.

---

## 0. Inserir Nome e Escolher Género

Aparece **antes** da primeira criação de personagem (tanto pelo PLAY como pelo CUSTOMIZE):

```
┌──────────────────────────────┐
│  INSERIR NOME                │  [ ______________ ]
│                              │
│  ESCOLHE O TEU GÉNERO        │
│   ( ) Masculino  ( ) Feminino│
│                              │
│            [ CONTINUAR ]     │
└──────────────────────────────┘
```

| Campo | Regra |
|---|---|
| **Nome** | Alcunha de 3–16 caracteres, filtrada. Não é o nome Roblox — o Registo não liga a contas |
| **Género** | **Masculino** ou **Feminino** — define o **tronco** e o **conjunto de olhos** |

**O que o género decide:**

| Género | Tronco | Olhos disponíveis no sorteio |
|---|---|---|
| **Masculino** | Tronco masculino (R6) | Olhos **masculinos + neutros** (`sharp`, `lidded` + `wide`) |
| **Feminino** | **Tronco feminino** (R6) | Olhos **femininos + neutros** (`almond`, `round` + `wide`) |

> O género **não** bloqueia roupa, raça, traits, estilo de luta nem atributos. Só muda o tronco e o pool de olhos.

---

## Fluxo da Atribuição (CUSTOMIZE)

```
[Menu: CHROMEHAVEN]
        │
        ├── PLAY (1.ª vez) ─► [Inserir Nome + Género] ─► Criação
        ├── PLAY (já criado) ─────────────────────────► Hub (Setor 07)
        │
        └── CUSTOMIZE ─► [Inserir Nome + Género, se 1.ª vez]
               │
               ▼
        ┌──────────────────────────────┐
        │ 1. AVATAR (R6)               │  corpo, roupa e cabelo do avatar Roblox
        │    → tronco do género        │  paleta racial aplicada
        ├──────────────────────────────┤
        │ 2. APARÊNCIA  [ GIRAR ]      │  cada elemento sorteado separadamente:
        │                              │  olhos · nariz · boca · extra · íris · pele · cabelo
        ├──────────────────────────────┤
        │ 3. RAÇA       [ GIRAR ]      │  raridade + peso + pity 50
        ├──────────────────────────────┤
        │ 4. TRAITS     [ GIRAR I ]    │  cada uma independente
        │               [ GIRAR II ]   │
        │               [ GIRAR III ]  │
        ├──────────────────────────────┤
        │ 5. ESTILO INICIAL (arma)     │  escolha: Bruto · Lâmina · Lança · Gatilho · Técnico
        ├──────────────────────────────┤
        │ 6. RESUMO     [ ATRIBUIR ]   │  alcunha + género + build
        └──────────────────────────────┘
               │
               ▼
        Cinemática de confirmação (OBRIGATÓRIA — não dá para saltar)
               │
               ▼
           Hub (Setor 07)
```

### 1. Avatar *(automático — não tem ecrã próprio na UI)*
- O personagem é **R6** e usa o avatar Roblox do jogador: corpo, roupa e cabelo vêm de lá.
- O **tronco** é ajustado ao género escolhido (masculino/feminino).
- A **raça sobrescreve a paleta de pele** (o tom exato é sorteado dentro da gama racial — ver [[Lista de Raça]]) e o rosto Roblox é **removido** (a cara é sempre gerada por PNG).
- O **cabelo é sempre o do avatar**. Dentro do jogo há um **cabeleireiro** no hub para quem quiser trocar (cor e/ou corte).

### 2. Aparência — [ GIRAR ]
- Um giro sorteia **cada elemento separadamente**, com o seu próprio sorteio:
  - **Olhos** — do pool do género (masculino: `sharp`, `lidded`, `wide` · feminino: `almond`, `round`, `wide`)
  - **Sobrancelhas** · **Nariz** · **Boca** · **Extra** (nenhum / implante óptico / sinais / cicatriz / circuito)
  - **Cor de íris**
  - **Cor de pele** — sorteada dentro da **gama racial** (muda se a raça mudar)
  - **Cor de cabelo**
- **Não há escolha por peça.** Giras, vês, aceitas ou giras outra vez. Sem barra de customização.
- A cara é desenhada em **PNG** (pisca, íris mexe) — ver [[Aparência (R6 + regras)]]. As medidas e as regras de cada peça estão em [[Exemplos de Rosto]].
- No CUSTOMIZE é grátis e ilimitado.

### 3. Raça — [ GIRAR ]
- Sorteia com os pesos da tabela de [[Lista de Raça]] (Humanos 40% … Riftborn 5%).
- **Pity:** 50 giros sem Lendário garantem uma raça **Lendária** no seguinte (na v1, Riftborn). Contador visível: *"Pity: 12/50"*.
- Histórico das últimas 3 tiragens visível.
- Trocar de raça **re-sorteia a cor de pele** dentro da nova gama racial; o resto da cara mantém-se.
- No CUSTOMIZE é grátis e ilimitado.

### 4. Traits — [ GIRAR I ] [ GIRAR II ] [ GIRAR III ]
- **Três pistas independentes.** Girar a Trait II **não mexe** na I nem na III.
- Cada pista mostra a sua raridade e o seu histórico (3).
- No CUSTOMIZE é grátis e ilimitado.
- Os Traits são passivas que mudam como se joga — ver [[Traits]].

### 5. Estilo Inicial (arma inicial)
Uma **escolha** (não é giro): o primeiro estilo de luta e a arma com que sais da Estação de Registo.

| Estilo | Atributo principal | Arma inicial | Fantasia |
|---|---|---|---|
| **Bruto** | Força | Marreta curta (impacto) | Peso, atordoamento, quebra de guarda |
| **Lâmina** | Destreza | Faca de combate (corte) | Ritmo, desvio, cortes rápidos |
| **Lança** | Força + Destreza | Lança curta (perfuração) | Alcance e controlo de distância |
| **Gatilho** | Destreza | Pistola analógica (fogo) | Precisão sem depender de implantes |
| **Técnico** | Cibernética | Drone de bolso (tecnológica) | Controle, hacking, dano à distância |

Regras:
- Todos os estilos podem ser escolhidos por **qualquer raça** (a raça muda a eficiência, não a permissão).
- A arma inicial é **Comum** e vem com o estilo (2 habilidades básicas).
- **Trocar de estilo** mais tarde: instrutor no hub, custa Chrome. A arma inicial fica no inventário.
- Um Pureblood que escolha **Técnico** ou **Gatilho** smart-link joga com as limitações de CIB baixa — o jogo avisa antes de confirmar.

### 6. Resumo — [ ATRIBUIR ]
- Mostra: nome, género, raça (com marcas e paleta), cara, as três traits, estilo inicial + arma, atributos iniciais (com modificadores raciais), tolerância a implantes e reputação inicial.
- Botão **ATRIBUIR** → grava o perfil no servidor → **cinemática obrigatória** (não skippable; a melhorar) → hub.

---

## O que fica guardado (perfil)

O servidor guarda e valida:

| Campo | Exemplo |
|---|---|
| `Name` | alcunha (3–16 caracteres, filtrada) |
| `Gender` | `"Masculino"` / `"Feminino"` |
| `Look.FaceSeed` | número que gera a cara base |
| `Look.Style` | `{ Eye, Brow, Nose, Mouth, Extra }` |
| `Look.Skin` / `Look.Iris` / `Look.Hair` | cores RGB (pele dentro da gama racial) |
| `Race` | `"Hollowed"` |
| `Traits` | `{ "T1": "...", "T2": "...", "T3": "..." }` |
| `FightStyle` | `"Lâmina"` |
| `StartWeapon` | `"Faca de combate"` |
| `Pity` | contador de giros sem Lendário |
| `History` | últimas 3 tiragens de cada pista |
| `Created` | se já fez o primeiro PLAY |

> **Servidor autoritativo:** o cliente só envia pedidos (`Spin`, `SetName`, `SetGender`, `SetFightStyle`, `Confirm`); o sorteio, o pity e a validação acontecem no servidor.

---

## Depois de entrar na cidade

| Ação | Onde | Custo |
|---|---|---|
| **Girar Aparência** | Hub ou menu | Baixo (Chrome) |
| **Girar Raça** ("recorrer") | Posto do Registo (hub) | Alto (Chrome) |
| **Girar Trait I / II / III** | Hub | Médio (Chrome), por pista |
| **Re-atribuição** (raça ou trait) | Doutor Lim, mercado negro do 07 | Barato, mas **risco** (marca, dívida, ou defeito) |
| **Trocar de estilo / arma** | Instrutor do hub | Médio (Chrome) |
| **Trocar o cabelo** | **Cabeleireiro** do hub | Baixo (Chrome) |
| **Mudar o nome** | Posto do Registo | 1.ª grátis; depois caro |
| **Disfarces** (esconder marcas) | Itens de inventário | Encontrados / comprados |

Regras:
- Não se pode girar durante um contrato ativo.
- Giros em jogo **nunca** afetam as outras pistas.
- A cara mantém-se ao girar a raça; só muda a paleta de pele e as marcas.
- **Uma personagem por conta na v1** (no futuro haverá mais slots).

---

## Regras de criação (resumo)

1. **Primeiro:** nome + género. Depois: criação.
2. **Sem barra de customização.** Nada de sliders, nada de escolher peça a peça.
3. **Cinco pistas de giro independentes:** Aparência · Raça · Trait I · Trait II · Trait III, mais **uma escolha:** Estilo Inicial.
4. **Grátis no CUSTOMIZE**, pago em jogo.
5. **Género** muda o tronco e o pool de olhos (masculinos+neutros / femininos+neutros).
6. **Aparência:** cada elemento é sorteado separadamente (olhos, nariz, boca, extra, íris, pele, cabelo).
7. **A raça decide parte do corpo:** gama de pele + marcas raciais (escondíveis com itens).
8. **A cara é sempre PNG** — nunca o rosto Roblox.
9. **A cinemática de confirmação é obrigatória.**

---

## Ligações

- [[Visão Geral]] · [[Historia-Enredo]] · [[Lore e Mundo]]
- [[Lista de Raça]] · [[Atributos]] · [[Progressão e Níveis]]
- [[Aparência (R6 + regras)]] · [[Exemplos de Rosto]] · [[Criação de Personagem (UI)]]
- [[Traits]] · [[Estilos de Luta]] · [[Armas]] · [[Menu Principal]]

---

## Decisões fechadas

- [x] **PLAY com personagem por criar:** aparece "Inserir Nome" e "Escolhe o teu género" e segue direto para a criação de personagem.
- [x] **Avatar do jogador** (corpo, roupa, cabelo); olhos, nariz, boca, **cor de pele**, **cor de cabelo** e restantes elementos são sorteados **separadamente**.
- [x] **Mais do que uma personagem no futuro: sim** — mas na v1 só **uma**.
- [x] **A cinemática de confirmação é obrigatória** (não skippable; tem de ser melhorada).
- [x] **Cabelo:** sempre do avatar, mas há **cabeleireiro** no hub para trocar.
- [x] **Disfarces são itens de inventário.**
- [x] **Estilo inicial (arma inicial)** adicionado como passo 5 da criação.

## Decisões por fechar

- [ ] O **estilo inicial** pode ser trocado livremente antes do primeiro PLAY?
- [ ] O cabeleireiro troca só a **cor** ou também o **corte** (acessório de cabelo)?
- [ ] O género pode ser mudado mais tarde (clínica) ou é fixo?
