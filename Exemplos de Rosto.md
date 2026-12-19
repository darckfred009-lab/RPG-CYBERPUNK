---
status: rascunho
tags:
  - chromehaven
  - sistema-de-personagem
  - arte
  - referencias
atualizado: 2026-12-14
---

# Exemplos de Rosto

> **O que é isto:** o catálogo da cara em **números e regras**, não em desenhos. As folhas de exemplo foram apagadas — não convenceram; ficam as medidas reais dos PNG, o que cada peça faz e o que a faz falhar. E a régua visual vem de **cinco caras cyberpunk** (Edgerunners e Psycho-Pass): é nelas que os olhos, o nariz e a boca se inspiram.

**Como ler:** cada peça tem **geometria** (onde e quanto ocupa na placa), a **tabela** de variantes e as **regras** que não se quebram. As medidas vêm dos PNG em `Chromehaven/Assets/Faces` (placa de **256 × 128**).

---

## Índice

| # | Secção | O que fixa |
|---|---|---|
| — | [[#A régua — caras cyberpunk\|Caras cyberpunk]] | olhos, nariz e boca: a origem das formas |
| 01 | [[#01 · Olhos\|Olhos]] | 5 formas, 2 estados, os pesos de tinta da cara |
| 02 | [[#02 · Sobrancelhas\|Sobrancelhas]] | 4 traços e a regra cabelo × 0,65 |
| 03 | [[#03 · Nariz\|Nariz]] | 3 marcas: o nariz como pista, não como forma |
| 04 | [[#04 · Boca\|Boca]] | 6 bocas e a largura máxima |
| 05 | [[#05 · Extras\|Extras]] | 4 marcas + vazio, por baixo dos olhos |
| 06 | [[#06 · Íris\|Íris]] | 8 cores e o que cada raça faz ao olho |
| 07 | [[#07 · Pele\|Pele]] | 22 tons em 6 gamas raciais |
| 08 | [[#08 · Cabelo\|Cabelo]] | 8 cores e a sobrancelha que as segue |
| 09 | [[#09 · Combinações\|Combinações]] | 6 caras completas, uma por raça |
| 10 | [[#10 · Camadas\|Camadas]] | anatomia z0–z6 e o resultado final |

---

## A placa em números

```
x 0 ─────────────────────────────── x 256
    sobrancelhas    y 15–32
    olhos           y 28–73      íris em x 84 e x 176
    nariz           y 80–90
    boca            y 96–101     (aberta até y 117)
y 128 ───────────────────────────────
```

| Regra | Valor |
|---|---|
| Eixo vertical | **x = 128** — nariz e boca centrados; as íris a ±46 px (x ≈ 84 e x ≈ 176) |
| Banda dos olhos | y **28–73**; a íris tem **26 × 24 px** e nunca cresce |
| Espaço entre olhos | **11–15 px** na linha da pestana; a íris fica a 25 px do nariz |
| Largura da boca | ≈ **50 px** (metade de um olho); nunca mais larga que a distância entre as íris (67 px) |
| Tinta | `#0A0A10`; esclera `#F1F2F6` — **nunca** branco puro |
| Pesos | pestana **3–4 px** · sobrancelha **2,5–4 px** · boca **1,5–2 px** · nariz **≈1 px** |

> A cara tem **quatro pesos de tinta**. Se dois ficam iguais, a cara achata e passa a ler-se como desenho de criança. A pestana manda; o nariz obedece.

---

## A régua — caras cyberpunk

> **Decisão:** os **olhos, o nariz e a boca** do Chromehaven desenham-se a partir destas cinco caras. Não são moodboard decorativo — são a **origem das formas**. O que as cinco têm em comum: esclera curta, íris pequena, pestana pesada, nariz reduzido a uma sombra e boca pequena e fina.

### 1 · Lucy — Edgerunners

![[ref-cara-lucy.jpg|520]]

- **Olhos:** amêndoa larga, pestana superior grossa que acaba em bico; íris pequena com anel claro e pupila mínima.
- **Nariz:** uma sombra em "v" invertido + meia linha de narina. Sem ponte.
- **Boca:** pequena, lábio inferior marcado, canto direito a subir.
- **Transpor:** `almond` + `arched` + `dot` + `smirk`.
- **Fonte:** [Cyberpunk Wiki — Lucy](https://cyberpunk.fandom.com/wiki/Lucy) (arte de *Edgerunners*).

### 2 · David — Edgerunners

![[ref-cara-david.jpg|520]]

- **Olhos:** pálpebra pesada, canto exterior descaído; esclera curta, íris quase toda à vista, pupila pequena.
- **Nariz:** um triângulo escuro e mais nada.
- **Boca:** reta, fina, sem curva.
- **Transpor:** `lidded` + `thick` + `dot` + `flat`. As linhas de cyberware a seguir o osso da face inspiram o `tattoo`.
- **Fonte:** [Cyberpunk Wiki — David Martinez](https://cyberpunk.fandom.com/wiki/David_Martinez).

### 3 · Rebecca — Edgerunners

![[ref-cara-rebecca.jpg|520]]

- **Olhos:** redondos, esclera pequena, íris em **anéis concêntricos** rosa/ouro.
- **Nariz:** um ponto.
- **Boca:** pequena, curva suave, lábio fino.
- **Transpor:** `round` + `dot` + `small`. O anel da íris é a licença para o Riftborn / Synth-kin.
- **Fonte:** [Cyberpunk Wiki — Rebecca](https://cyberpunk.fandom.com/wiki/Rebecca).

### 4 · Akane — Psycho-Pass

![[ref-cara-akane.jpg|520]]

- **Olhos:** amêndoa grande com pestana dupla (linha + sombra), íris castanha, pupila pequena, olhar baixo.
- **Nariz:** uma linha vertical curta e uma sombra de narina — quase nada.
- **Boca:** pequena, fechada, lábio superior fino.
- **Transpor:** `almond` + `line` + `small`.
- **Fonte:** [Psycho-Pass Wiki — Akane Tsunemori](https://psychopass.fandom.com/wiki/Akane_Tsunemori).

### 5 · Kogami — Psycho-Pass

![[ref-cara-kogami.jpg|520]]

- **Olhos:** pálpebra pesada, olhar de lado, sombra por cima da esclera.
- **Nariz:** ponte longa com sombra e narina definida — o mais desenhado dos cinco.
- **Boca:** larga e fina, sem curva; maxilar marcado.
- **Transpor:** `lidded` + `stern`. O nariz inspira o `line` com sombra, **não** a narina.
- **Fonte:** [Psycho-Pass Wiki — Shinya Kogami](https://psychopass.fandom.com/wiki/Shinya_Kogami).

### O que se copia, peça a peça

| Peça | Referência principal | Transpor | Não transpor |
|---|---|---|---|
| Olhos | Lucy, Kogami | pestana pesada, íris pequena, esclera curta | eyeliner colorido, cílios, sombra de olho |
| Sobrancelhas | David, Lucy | espessura e ângulo | pelos desenhados um a um |
| Nariz | David, Akane | sombra mínima, 1–2 traços | narinas, ponte, brilho |
| Boca | Rebecca, David | boca pequena, lábio fino, uma curva | dentes, língua, lábios pintados |
| Extras | David | linhas de cyberware a seguir o osso | circuitos a cobrir a cara toda |

> **O que não entra:** sombreado de rosto (a placa é plana — a sombra vem da luz do jogo), maquilhagem, e a boca larga do Kogami, que aos 256 px comeria o queixo.

*Imagens usadas apenas como referência interna (frames de anime e arte promocional).*

---

## 01 · Olhos

**Geometria:** cada olho ocupa ~100 × 40 px; o par está centrado no eixo, com as íris em (84, 53) e (176, 53). O PNG fechado tem **o mesmo enquadramento** do aberto — trocar um pelo outro não move nada.

**Referência:** pestana de Lucy e Kogami; pálpebra pesada de David (`lidded`); íris pequena de Akane.

| Código | Nome na UI | Sorteio | Forma (px) | Par natural |
|---|---|---|---|---|
| `almond` | Amêndoa | Feminino | 99 × 40 · canto exterior levantado 6 px | Arqueada |
| `sharp` | Afiado | Masculino | 103 × 46 · o mais alto do lote; canto em bico | Inclinada |
| `round` | Redondo | Feminino | 91 × 38 · a menor altura; íris quase toca a pálpebra | Arqueada |
| `lidded` | Caído | Masculino | 97 × 37 · pálpebra cobre 1/3 da íris | Direita |
| `wide` | Aberto | M + F | 103 × 41 · pálpebra paralela, íris centrada | Grossa |

**Regras**

1. A **pestana superior** é o traço mais pesado da cara (3–4 px); o canto exterior é o único sítio onde afina em bico.
2. A esclera é `#F1F2F6`, **nunca branco puro** — branco puro faz glow e parece plástico.
3. A íris é **sempre 26 px**. Os estilos mudam a pálpebra, não o olho: nada de "olho maior" como recompensa.
4. Fechado = **uma linha por olho + 1–2 traços de crease**, sem esclera e sem íris.
5. Nunca toca na sobrancelha: ficam **6–8 px de pele** entre as duas.

**Evitar**

- Redondo com Caído: olho pequeno + pálpebra pesada = olho fechado.
- Aberto com Grossa em ecrãs pequenos: a cara fica uma sobrancelha só.
- Pupila grande em todas as cores: o lote fica com o mesmo olhar e perde-se o estilo.

> [!warning] Bug conhecido no código
> `FaceBuilder.lua` → `handle.Blink()` troca apenas `open.Visible` / `closed.Visible`. A **íris** (z=1) fica sempre visível e, como o PNG fechado não traz esclera, aparecem **dois círculos coloridos a flutuar** sob as pálpebras fechadas.
> Correção mínima: `iris.Visible = false` em `Blink()` e `= true` em `Unblink()`. **Ainda não aplicada — à espera de confirmação.**

---

## 02 · Sobrancelhas

**Geometria:** o par ocupa x **51–204**, y **15–32**. Cada sobrancelha tem ~70 px de comprimento e **2,5–4 px** de espessura; a inclinação vai de 0° (Direita) a ~12° (Inclinada).

**Referência:** espessura de David, ângulo de Lucy — pelos lisos, sem desenhar fio a fio.

| Código | Nome na UI | Assinatura | Com |
|---|---|---|---|
| `straight` | Direita | Linha horizontal; 2,5 px; quase sem curva. Calma e adulta. | Caído, Aberto |
| `arched` | Arqueada | Curva alta no meio, ponta fina; 3 px. Elegante, com ironia. | Amêndoa, Redondo |
| `thick` | Grossa | Traço cheio, 4 px, ponta romba. Presença física. | Aberto, Bruto / Lâmina |
| `slanted` | Inclinada | Desce para o centro; 3,5 px. Ameaça ou concentração. | Afiado, Caído |

**Regras**

1. Cor = **cabelo × 0,65** (ex.: `#3A2A21` → `#251B15`). Sempre mais escura que o cabelo, para ler como sombra e não como adesivo.
2. Nunca mais grossa que **pestana × 1,4** — a sobrancelha não compete com o olho.
3. Distância ao olho **fixa** (6–8 px): trocar de sobrancelha não muda a testa.
4. Inclinada só com olhar agressivo; em Amêndoa lê-se como raiva cómica.

**Evitar**

- Sobrancelha exatamente da cor do cabelo: desaparece no cabelo.
- Arqueada + Redondo: cara de boneca.
- Grossa em caras vistas a 0,5×: vira um bloco.

---

## 03 · Nariz

**Geometria:** **1–2 traços**, x **121–135**, y **80–90** (10 px de altura). Nunca preenchido.

**Referência:** o triângulo de David e a linha de Akane — sombra mínima, nunca ponte.

| Código | Nome na UI | Marca | Tamanho |
|---|---|---|---|
| `dot` | Ponto | Um ponto no eixo, sob os olhos | 5 × 5 |
| `line` | Linha | Traço vertical curto | 6 × 10 |
| `v` | V | Duas linhas em V | 14 × 6 |

**Regras**

1. O nariz é uma **pista**, não uma forma: sem narinas, sem sombra de dorso, sem ponte.
2. Vive no eixo **x = 128**; 1 px de desvio já se lê como cara torta.
3. Distância mínima à boca: **6 px** (a boca começa em y 96).
4. Escolhe-se pelo **ângulo** (ponto / linha / V), nunca pelo tamanho.

**Evitar**

- Nariz com preenchimento: o rosto ganha um buraco.
- Nariz a tocar na boca: parece bigode.
- V grande: é o único traço que, exagerado, faz a cara parecer um emoji.

---

## 04 · Boca

**Geometria:** linha em y **96–101**; a Aberta desce a y **117**. Largura **22–50 px**, centro no eixo (x ≈ 128).

**Referência:** a curva da Rebecca e a reta do David — uma só linha, sem lábios pintados.

| Código | Nome na UI | Largura | Marca |
|---|---|---|---|
| `neutral` | Neutra | 50 px | Curva suave para cima; repouso |
| `stern` | Séria | 48 px | Quase reta; frieza contida |
| `smirk` | Sorriso torto | 46 px | Assimétrica: só o canto direito sobe |
| `small` | Pequena | 22 px | Traço mínimo; jovem ou silenciosa |
| `open` | Aberta | 38 px | Lábio `#0A0A10` + interior rosado |
| `flat` | Plana | 44 px | Curta e seca; indiferença |

**Regras**

1. Largura ≈ **metade de um olho** (50 px); nunca mais larga que a distância entre as íris.
2. Traço médio (**1,5–2 px**): mais fino que a sobrancelha e que a pestana.
3. **Uma só curva**: cantos para cima, reta, ou um canto só. Sem dentes, sem língua, sem lábio duplo.
4. A **Aberta** é a única com dois tons e a única que parece estar a falar. Fora de combate, usa-se pouco.
5. A boca **não anima** na v1.

**Evitar**

- Aberta em repouso: a cara fica eternamente a meio de uma frase.
- Sorriso torto com sobrancelha Direita: a ironia perde-se.
- Boca fora do eixo: a cara inteira parece torta, mesmo com tudo o resto certo.

---

## 05 · Extras

**Geometria:** todos no **z=2**, por baixo dos olhos. Anel do implante: r ≈ 14 em torno da íris direita (176, 53).

| Código | Nome na UI | Onde | Leitura |
|---|---|---|---|
| `none` | Nenhum | — | Cara limpa; Humanos e Pureblood vivem aqui |
| `implant` | Implante óptico | anel no olho direito + marcas no esquerdo | Chrome; ciano fixo |
| `mole` | Sinais | x 100–153, y 84–91 | Dois grãos sob o olho; detalhe de semente |
| `scar` | Cicatriz | x 166–187, y 20–87 | Corte vertical sobre o olho; a única marca de carne |
| `tattoo` | Circuito | x 36–69, y 58–83 | PCB na bochecha; o mais cyberpunk |

**Regras**

1. **Um extra, no máximo** — é um slot, não uma camada de decoração.
2. Vive por baixo dos olhos: a esclera e a pálpebra tapam o que não deve ver-se.
3. Implante e circuito são **ciano fixo** `(120, 245, 255)`; não mudam com a íris.
4. Move com a íris (**±1,2%** / **±0,8%**), para o anel não descolar do olho.
5. Cicatriz e sinais são **opacos e tingidos pela pele**, para parecerem carne e não tinta.

**Evitar**

- Anel do implante no olho errado (ou centrado na cara em vez da íris).
- Circuito + cicatriz: dois extras, duas histórias, nenhuma legível.
- Extra que toca na boca ou sai da placa — a placa é um retângulo, não um decalque livre.

---

## 06 · Íris

| Cor | Hex | Uso |
|---|---|---|
| Âmbar | `#F0B24A` | Quente; contraste imediato com pele fria |
| Ciano | `#5FD4E8` | Assinatura Synth-kin / Chrome |
| Verde | `#6FE39A` | Natural raro; salta no meio de cinzentos |
| Magenta | `#E85FA8` | Riftborn / cor de rua |
| Rubi | `#E8574F` | Perigo; usar pouco |
| Violeta | `#A98BF5` | Neo-noir; meio-termo entre frio e quente |
| Prata | `#C9D3DF` | Chrome-Blood; Hollowed com brilho baixo |
| Branco | `#E9EEF5` | Riftborn; quase sem contraste com a esclera |

**Regras**

1. Um PNG cinzento, oito cores: a cor **multiplica** o cinzento; a pupila e o brilho ficam por cima, opacos.
2. Diâmetro fixo (**26 px**). A cor nunca muda o tamanho.
3. Micro-movimento **±1,2% / ±0,8%**, a cada 1,8–5,5 s — é o único movimento da cara além da piscada.
4. É uma das **oito coisas sorteadas**, independente da pele, do cabelo e dos estilos.

| Raça | O que a íris ganha |
|---|---|
| Chrome-Blood | Reflexo metálico (Prata) |
| Hollowed | Olho opaco, sem brilho (Prata baixo) |
| Synth-kin | Anel de luz na íris (Ciano) |
| Riftborn | Pupilas erradas (Magenta / Branco) |

---

## 07 · Pele

| Raça | Tons | Gama |
|---|---|---|
| **Humanos** | 6 naturais | `(241,206,178)` `(224,177,138)` `(198,143,105)` `(161,110,77)` `(120,79,55)` `(86,56,40)` |
| **Chrome-Blood** | 3 frios / pálidos | `(206,216,224)` `(190,203,214)` `(176,190,202)` |
| **Pureblood** | 4 naturais uniformes | `(241,214,192)` `(228,196,170)` `(212,178,150)` `(196,160,132)` |
| **Hollowed** | 3 cinzentos | `(166,168,170)` `(150,152,155)` `(134,136,139)` |
| **Synth-kin** | 4 sintéticos | `(232,226,218)` `(214,206,196)` `(196,186,174)` `(172,162,150)` |
| **Riftborn** | 2 pálidos | `(214,226,232)` `(200,214,222)` |

O jogador **nunca escolhe** o tom: é sorteado dentro da gama da raça. Girar a raça re-sorteia a pele dentro da nova gama e mantém o resto da cara. O rosto PNG é line art, por isso assenta nos 22 tons sem ajustes — mas em pele clara a tinta é o **único** contraste, e é por isso que a esclera não pode ser branca.

---

## 08 · Cabelo

| Cor | Hex | Sobrancelha (× 0,65) | Leitura |
|---|---|---|---|
| Preto | `#14171D` | `#0D0E12` | Base; contraste máximo com pele pálida |
| Castanho escuro | `#3A2A21` | `#251B15` | Natural; o mais seguro para Humanos |
| Castanho | `#6B4A33` | `#453021` | Natural quente; tons médios |
| Acobreado | `#9A4A2F` | `#64301E` | Natural raro; puxa o calor da pele |
| Loiro acinzentado | `#C8B48C` | `#82755B` | Natural frio; cuidado com pele muito clara |
| Prateado | `#C9D2DC` | `#82888F` | Chrome-Blood / Synth-kin; lê-se como metal |
| Branco | `#E8EDF3` | `#969A9D` | Riftborn / Hollowed; quase sem contraste |
| Magenta neon | `#D9569B` | `#8D3764` | Cor de rua; só no giro ou no cabeleireiro |

O cabelo **não é PNG**: é o acessório do avatar, pintado com a cor sorteada (`Handle.Color` e `SurfaceAppearance.Color`). O cabeleireiro do hub troca cor e corte. As sobrancelhas são a única camada da cara que segue essa cor.

---

## 09 · Combinações

Seis caras completas, uma por raça, montadas como o **GIRAR** faria — não escolhidas à mão.

| Raça | Olhos | Sobrancelha | Nariz | Boca | Extra | Porque funciona |
|---|---|---|---|---|---|---|
| Humanos | Amêndoa | Direita | Linha | Neutra | Nenhum | Nada de mais, nada de menos; a régua |
| Chrome-Blood | Afiado | Inclinada | V | Séria | Implante | Frio e cortante, com o ciano a puxar o olho |
| Pureblood | Amêndoa | Arqueada | Linha | Sorriso torto | Sinais | Confiança de linhagem, sem agressão |
| Hollowed | Caído | Direita | Ponto | Plana | Cicatriz | Cansaço como assinatura; nada a competir |
| Synth-kin | Aberto | Grossa | V | Aberta | Circuito | A mais legível à distância; a boca fecha o conjunto |
| Riftborn | Redondo | Arqueada | Ponto | Pequena | Nenhum | Doce, mas com a íris errada — o contraste é o ponto |

---

## 10 · Camadas

| z | Camada | Conteúdo |
|---|---|---|
| **0** | Pele | Não é PNG: tom sorteado na raça + `BodyColors` do avatar |
| **1** | Íris | Dois círculos de 26 px, tingidos; aparecem pelo buraco da esclera |
| **2** | Extra | Implante, sinais, cicatriz ou circuito; por baixo dos olhos |
| **3** | Olhos | O PNG aberto ou fechado; a piscada troca `Visible` |
| **4** | Sobrancelhas | Traço branco tingido com cabelo × 0,65 |
| **5** | Nariz | Ponto, linha ou V |
| **6** | Boca | A camada do topo |

**A placa:** `ChromeFacePlate`, 98% da cabeça × **0,04** de espessura, invisível, com um `SurfaceGui` **256 × 128** `FixedSize`, `LightInfluence = 0`, `ZIndexBehavior = Sibling`. No máximo **sete `ImageLabel`**, e a placa nunca é recriada por frame.

**A piscada:** entre **2,2–6,8 s**, fecho de **0,07–0,12 s**, **16%** de chance de piscada dupla. Troca de `Visible`, nunca de `Image` (evita flicker).

---

## Outras referências

### Deepwoken — o ecrã de criação

![[ref-deepwoken-criacao.jpg|640]]

**O que aproveitar:** o personagem é o herói do ecrã, centrado e iluminado, com a UI encostada às margens. O **GIRAR** tem nome, preço e botão próprio — o acaso é uma ação, não um slider. E há um cartão que **explica** o que saiu ("Chain: …"), o que faz o sorteio parecer conteúdo.

**O que evitar:** a pedra, o pergaminho e a tipografia medieval — em Chromehaven isso lê-se como fantasia. E o reroll a pagar: os spins de **raça** são grátis dentro do CUSTOMIZE, com pity **50**.

**Fonte:** [Deepwoken Wiki — Character Creation](https://deepwoken.fandom.com/wiki/Character_Creation).

### Deepwoken — as grelhas de peças

![[ref-deepwoken-grelhas.jpg|560]]

**O que aproveitar:** cada peça é mostrada **na própria cara**, com a mesma luz, o mesmo tom de pele e o mesmo enquadramento — por isso a diferença entre duas bocas se lê num segundo.

**O que evitar:** a grelha **é** um picker; o jogador escolhe olho a olho. Em Chromehaven não há escolha individual: há um **GIRAR** que sorteia as oito coisas de uma vez. A grelha fica como arquivo de arte, não como ecrã de jogo.

**Fonte:** captura de vídeo de criação de personagem de Deepwoken ([YouTube](https://www.youtube.com/watch?v=xk8AJsDxrKg)), recortada para a coluna das peças.

### Devil Hunter — o olho em anel

![[ref-devil-hunter-olho.jpg|700]]

**O que aproveitar:** a íris é um **anel concêntrico** dentro de uma esclera quase branca — um olho que se lê de longe e diz "isto não é humano". É o que o Riftborn e o Synth-kin precisam: a cor do lote mais **uma aberração** controlada (anel de luz, pupila errada).

**O que evitar:** o olho-espiral como default e o vermelho de sangue em toda a paleta. Em Chromehaven o anel é **ciano fino**; o magenta é raro e o vermelho é perigo.

**Fonte:** capa de vídeo do jogo *Devil Hunter* (Roblox) no YouTube.

### Devil Hunter — cartaz / paleta

![[ref-devil-hunter-cartaz.jpg|620]]

**O que aproveitar:** pele pálida e dessaturada contra neon saturado; contorno de tinta só nas **bordas** (cabelo, maxilar, pálpebra) e superfícies lisas por dentro. É a receita do nosso PNG: linha escura nas pálpebras e na boca, resto pintado.

**O que evitar:** sangue, dentes e texturas de horror no rosto do jogador. O "errado" é sempre um detalhe controlado.

**Fonte:** [Devil Hunter no Roblox](https://www.roblox.com/games/131079272918660/Devil-Hunter).

---

## Regras fechadas

- [x] A cara é **pintura em PNG**, não geometria: sete camadas, placa de 256 × 128.
- [x] Os olhos, o nariz e a boca nascem de **cinco caras de referência** (Lucy, David, Rebecca, Akane, Kogami).
- [x] **Sem barra de customização.** Um botão, **GIRAR**, sorteia as **oito** coisas: olhos, sobrancelhas, nariz, boca, extra, íris, pele, cabelo.
- [x] Os olhos são a única peça com **dois estados**; a piscada troca `Visible`.
- [x] A íris fica **por baixo** dos olhos e é a única camada que se move sozinha.
- [x] As sobrancelhas **nunca** têm cor própria (cabelo × 0,65).
- [x] Pele e cabelo não se escolhem: vêm da raça, do giro e do avatar.
- [x] A cara é **determinística** a partir de `Look.FaceSeed`; o `Style` só substitui a peça escolhida.

---

## Ficheiros

As folhas 01–10 (1760 px de largura) foram **apagadas** — não convenceram. O gerador ficou em `Chromehaven/Assets/gen_rosto.ps1` e as peças em `Assets/Faces`, para uma segunda tentativa.

| Ficheiro | Tamanho | Conteúdo |
|---|---|---|
| `ref-cara-lucy.jpg` | 700 × 619 | cara de Lucy (*Edgerunners*) |
| `ref-cara-david.jpg` | 700 × 682 | cara de David (*Edgerunners*) |
| `ref-cara-rebecca.jpg` | 640 × 662 | cara de Rebecca (*Edgerunners*), íris em anel |
| `ref-cara-akane.jpg` | 700 × 635 | cara de Akane (*Psycho-Pass*) |
| `ref-cara-kogami.jpg` | 700 × 660 | cara de Kogami (*Psycho-Pass*) |
| `ref-deepwoken-criacao.jpg` | 1200 × 750 | ecrã de criação de Deepwoken |
| `ref-deepwoken-grelhas.jpg` | 787 × 1107 | grelhas de sobrancelhas / olhos / boca |
| `ref-devil-hunter-olho.jpg` | 952 × 680 | íris em anel concêntrico |
| `ref-devil-hunter-cartaz.jpg` | 960 × 540 | paleta neon + contorno de tinta |

### IDs no `FaceBuilder.lua`

| Peça | IDs |
|---|---|
| Íris | `131895854790583` |
| Olhos | `almond` 118406525599773 / 125301812657160 · `sharp` 115407624068776 / 112699183713394 · `round` 97414856803433 / 96304272182372 · `lidded` 85806948124507 / 93537985807206 · `wide` 117334355259520 / 120233799410644 |
| Sobrancelhas | `straight` 92007250123932 · `arched` 134361176009596 · `thick` 74399366212571 · `slanted` 72540489722433 |
| Nariz | `dot` 74477688763374 · `line` 138010277080403 · `v` 118034066807070 |
| Boca | `neutral` 105024557102393 · `stern` 118844794539820 · `smirk` 70465528895571 · `small` 113663814102671 · `open` 88706770971909 · `flat` 133048259179318 |
| Extras | `implant` 121612477262374 · `mole` 76002410837062 · `scar` 103543075589156 · `tattoo` 129961744268534 |

---

## Pendências

- [ ] **Corrigir a piscada:** esconder a íris quando os olhos fecham (`FaceBuilder.lua`, `handle.Blink`).
- [ ] Decidir se o **extra** (anel do implante) fica visível de olhos fechados ou se esconde com a íris.
- [ ] Segunda tentativa de folhas — desta vez com as medidas acima, e só com 2–3 peças por folha em vez de uma grelha.

---

## Ligações

- [[Aparência (R6 + regras)]] · [[Criação de Personagem]] · [[Criação de Personagem (UI)]]
- [[Lista de Raça]] · [[Traits]] · [[Protagonista Exemplos]]
- [[Criação de Personagem (UI)#Passo ① — Aparência|fluxo de criação]] · [[Referências Visuais]]
