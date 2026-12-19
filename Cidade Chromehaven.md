---
status: rascunho
tags:
  - chromehaven
  - locais
  - cidade
atualizado: 2026-12-15
---

# Cidade Chromehaven

> *"Não há céu. Há um teto que alguém paga."*

> **O que é isto:** a cidade como **cenário** — a forma, os oito níveis, os doze setores e o que se vê em cada um. Cada setor tem uma descrição para ler e um **prompt** para colar no Gemini. Os sítios concretos — a estação, o bar, a clínica — estão em [[Locais Importantes]]; quem manda neles está em [[Facções]].

**Como usar:** lê a descrição e olha para a **imagem** que está por baixo. Se a imagem não servir, copia o **Prompt** e gera outra. Todos os prompts estão em inglês (os geradores entendem melhor) e partilham o mesmo bloco de estilo, para as imagens parecerem da mesma cidade.

As imagens desta nota estão em `Referências/` — foram geradas a partir destes prompts, uma por setor.

> [!tip] Como pedir outra imagem
> 1. Lê a descrição e escolhe o sítio.
> 2. Copia o **Prompt** (o bloco de código).
> 3. Cola no Gemini com *"gera uma imagem 16:9"* — e, se houver campo, os **Negativos**.
> 4. Se não gostares, muda **uma coisa por vez** (hora do dia, ângulo, quantidade de gente). Não reescrevas o prompt todo.

---

## A forma

Chromehaven é uma **arcologia fechada**: um cilindro de betão e vidro, com 78 anos, construído sobre uma **Fenda**. Três coisas a fixar antes de desenhar seja o que for:

1. **É vertical.** Oito níveis, de N0 (a Coroa) a N7 (o Fundo). A luz e o dinheiro entram por cima; a água e os corpos descem.
2. **É um anel.** Doze setores à volta de **A Agulha** — a torre do Registo, sem janelas, que desce até à Fenda.
3. **Está fechada.** O **Portão**, no Setor 07, não abre desde o ano 3. É a única abertura para o Estático — e está soldado por dentro.

> [!warning] Geometria proposta
> A lore fixa os **níveis** e o **Setor 07**; não fixa a planta nem os nomes dos outros setores. O que segue é a leitura mais simples: **doze fatias à volta de A Agulha**, com o Portão na fatia 07. Os nomes 01–12 são propostas. Se preferires anéis concêntricos, muda a planta e mantém as descrições — a luz e os materiais não dependem disso.

```text
        N0  +-------- A COROA --------+
        N1  |                           |
        N2  |        OS ANÉIS           |
        N3  |                           |
        N4  || PORTÃO                   |
        N5  ||                         |   A BUCHA
        N6  ||                         |
        N7  +-------- O FUNDO ----------+
                     \\  A FENDA  //
```

| Nível | Nome | O que se vê | Quem manda |
|---|---|---|---|
| **N0** | A Coroa | Mármore branco, luz de dia, fatos pretos, nenhum néon | Consórcio Meridian |
| **N1–N3** | Os Anéis | Vidro, escritórios, clínicas, anúncios, chuva do lado de fora | Consórcio · Casa Voss |
| **N4–N6** | A Bucha | Betão molhado, néon, mercados, cabos, multidão | Garras · Frente · Igreja |
| **N7** | O Fundo | Névoa, água, cabos, luz que vem de baixo, silêncio | Coristas |

> [!warning] Falta a imagem da **Coroa**
> É o único nível sem arte. A imagem que veio para aqui era uma repetição da Forja, por isso não entrou. Prompt pronto, se quiseres gerar: `white marble plaza at the top of a sealed arcology, grid ceiling of daylight lamps instead of sky, rain condensing on cold glass, black suits walking, no neon, no sky, a black windowless needle tower at the centre, cyberpunk, cinematic concept art, 16:9`

**A regra da profundidade.** Quanto mais desces, mais barato é o Chrome e mais caro é o corpo. E mais molhado é tudo: a água condensa na Coroa, pinga pelos Anéis, cai na Bucha como chuva e morre no Fundo, onde a Fenda a bebe. Ninguém limpa o fundo porque o fundo não é de ninguém.

**A regra da luz.** A Coroa tem lâmpadas de dia. Os Anéis têm vidro e chuva. A Bucha tem néon que ninguém paga. O Fundo não tem luz própria: é iluminado pela Fenda, de baixo para cima. É a única inversão da cidade — **no Fundo, a sombra de uma pessoa aponta para cima.**

**O Portão.** Fica no fim da rua principal do 07: quarenta metros de aço enferrujado, soldado por dentro, com quase oitenta anos de nomes riscados à faca. Tocar no Portão dá azar. Os Garras vendem "passes" que não abrem nada. O Consórcio não manda limpar porque a ferrugem é a prova de que a cidade ainda está fechada.

---

## O mapa

![[mapa-chromehaven.jpg|900]]
*Mapa da cidade — planta de superfície, com os bairros marcados a néon.*

> [!warning] O mapa ainda não é canon
> A lore diz **arcologia fechada**: um cilindro de oito níveis, sem céu e sem costa. O mapa mostra uma cidade aberta, à beira-mar, com portos e vias a sair do quadro. Serve como **planta de um só nível** (o N4, o mais largo, é o candidato natural) ou como o "antes" da cidade. Para o canon falta um **corte**: o desenho em corte com os oito níveis, A Agulha ao centro e a Fenda em baixo. Fica em aberto — ver [[#Decisões por fechar]].

---

## Os doze setores

| # | Setor | Níveis | O que é | Facção |
|---|---|---|---|---|
| 01 | **O Pulso** | N0–N1 | A base de A Agulha, tribunais, Registo central | Consórcio |
| 02 | **A Estufa** | N0–N2 | Casa Voss, jardins, clínicas de linhagem | Casa Voss |
| 03 | **A Vidraça** | N1–N3 | Escritórios, anúncios, a Arena do N2 | Consórcio |
| 04 | **Os Claustros** | N2–N4 | Igreja da Carne, hospícios, mercado de fé | Igreja |
| 05 | **A Praça** | N1–N4 | Clínicas legais, mnes, comércio, hotéis | ninguém |
| 06 | **O Matadouro** | N3–N5 | "Serviços Biológicos", Coletores | Coletores |
| 07 | **A Boca** | N4–N6 | Entrada, mercado negro, o hub | Garras |
| 08 | **A Oficina** | N4–N6 | Garagens, impressão, Synth-kin | Frente |
| 09 | **O Poço** | N5–N7 | Favela vertical, Coristas | Coristas |
| 10 | **A Forja** | N5–N7 | Água, energia, a Refinaria | Consórcio |
| 11 | **A Ferida** | N6–N7 | Colapsado, quarentena, a Fenda | ninguém |
| 12 | **O Arquivo** | N1–N3 | Backups do Registo, cemitério de dados | Consórcio |

---

### 01 · O Pulso
**N0–N1 · Consórcio Meridian · a administração**

![[setor-01-pulso.jpg|560]]

A base de A Agulha é um salão de mármore branco do tamanho de um hangar. Não há cadeiras: quem espera, espera de pé. O teto é uma grelha de lâmpadas de luz de dia que nunca se apaga — a Coroa não tem noite. As paredes são de aço escovado, sem um único cartaz. No chão, uma linha ciano de 1 px leva a um balcão a oitenta metros de distância. O único som é o ar condicionado e sapatos.

**Prompt**
```text
vast white marble hall at the base of a black windowless tower, grid ceiling of cold daylight lamps, brushed steel walls, a single thin cyan line on the floor leading to a distant counter, no furniture, tiny standing silhouettes, cyberpunk bureaucracy, cinematic concept art, near-black blue shadows, 16:9
```

---

### 02 · A Estufa
**N0–N2 · Casa Voss · o único verde**

![[setor-02-estufa.jpg|560]]

O único verde da cidade. Uma cúpula de vidro com plantas verdadeiras — orquídeas, fetos, um lago de carpas — e lâmpadas âmbar. O metal não passa da porta: há uma bandeja à entrada para deixar próteses, etiquetadas. Os vidros estão cobertos de condensação; lá fora, o néon azul dos Anéis. Cheira a terra e a cera. É o cheiro mais caro de Chromehaven.

**Prompt**
```text
victorian glass greenhouse inside a dark cyberpunk arcology, real orchids and ferns, warm amber lamps, condensation on the glass, dark wood benches, a carp pond, distant cold blue neon through the panes, no people, cinematic concept art, 16:9
```

---

### 03 · A Vidraça
**N1–N3 · Consórcio · o rosto corporativo**

![[setor-03-vidraca.jpg|560]]

O rosto corporativo da cidade: torres de vidro, passadiços suspensos, ecrãs publicitários do tamanho de prédios. Tudo é limpo e refletido. A chuva bate no vidro por fora e nunca toca nas pessoas. À noite, o setor parece uma placa de circuito ligada de lado. A Arena do N2 fica aqui, no fundo, como uma boca escura entre dois átrios.

**Prompt**
```text
cyberpunk corporate atrium at night, glass skybridges between towers, giant abstract advertising screens, rain on the outside of the glass, polished floor reflections, cold cyan light, no readable text, no people, cinematic concept art, 16:9
```

---

### 04 · Os Claustros
**N2–N4 · Igreja da Carne · a pedra**

![[setor-04-claustros.jpg|560]]

O único setor de pedra. Corredores de arcos baixos à volta da Igreja Afundada, hospícios, cozinhas de sopa e um mercado de velas e próteses de osso — doadas, nunca vendidas, oficialmente. A luz é quente e baixa; não há publicidade. As pessoas falam em voz baixa. O sino é uma chapa de casco. O chão está sempre molhado: a pedra não deixa a água descer.

**Prompt**
```text
narrow stone cloister inside a cyberpunk city, low arches, candlelit walls, wet flagstones, hanging cloth banners, warm amber light against cold blue shadows, no people, cinematic concept art, 16:9
```

---

### 05 · A Praça
**N1–N4 · ninguém · o comércio**

![[setor-05-praca.jpg|560]]

O nível comercial: clínicas legais, salas de mnes, casas de penhores, hotéis baratos e as qualificações da Corrida. Largo, cheio, bem iluminado, ruidoso. É aqui que se compra a memória de umas férias que nunca vais tirar. Os anúncios são educados; os preços não. Há sempre alguém a vender um bilhete para uma coisa que já aconteceu.

**Prompt**
```text
crowded cyberpunk commercial street at night, mne arcade storefronts, abstract neon signage, pawnshop windows, cheap hotel signs, wet pavement, steam vents, warm shop light against cold rain, distant silhouettes with umbrellas, cinematic concept art, 16:9
```

---

### 06 · O Matadouro
**N3–N5 · Os Coletores · "Serviços Biológicos"**

![[setor-06-matadouro.jpg|560]]

Oficialmente "Serviços Biológicos". Câmaras frias, cortinas de plástico, lâmpadas cirúrgicas azuis, aço inoxidável, carrinhas refrigeradas. O cheiro é industrial e limpo. Tudo tem um número, nunca um nome. Os Coletores são educados; é essa a pior parte. Ao fundo, uma porta com um vidro pequeno dá para uma sala onde alguém está a assinar um formulário.

**Prompt**
```text
industrial organ recovery facility, stainless steel tables, blue surgical lamps, hanging plastic curtains, cold fog, floor drains, numbered metal drawers, no people, cyberpunk, cinematic concept art, 16:9
```

---

### 07 · A Boca
**N4–N6 · Garras do 07 · o hub**

![[setor-07-boca.jpg|560]]

O hub. A única entrada legal, o maior mercado negro, quatro gangs numa trégua feita de exaustão. Chuva permanente, esgotos a céu aberto, néon a piscar porque ninguém paga a manutenção. A rua principal desce do Portão até às escadas do N7. As bancas vivem debaixo de lonas; a água corre pelo meio da rua e leva tudo o que não está amarrado.

**Prompt**
```text
rain-soaked cyberpunk market street ending at a giant rusted sealed gate, flickering cyan and magenta neon, tarps and crates, steam, open drains, cables overhead, distant silhouettes under umbrellas, cinematic concept art, 16:9
```

---

### 08 · A Oficina
**N4–N6 · Frente Sem Nome · as mãos**

![[setor-08-oficina.jpg|560]]

Garagens, gráficas, oficinas de corpo. Cheira a ozono, tinta e metal quente. Metade das pessoas aqui são Synth-kin; a outra metade são humanos que não fazem perguntas. Não há publicidade, só números de série pintados de preto. Nas paredes, cartazes de identidade em branco, à espera de um nome.

**Prompt**
```text
crowded cyberpunk garage workshop at night, hanging cables, half-built androids in service bays, printing presses, UV lamps, oily concrete floor, serial numbers painted over, no people, cinematic concept art, 16:9
```

---

### 09 · O Poço
**N5–N7 · Coristas · a favela vertical**

![[setor-09-poco.jpg|560]]

Uma favela vertical dentro de um antigo poço de ventilação: quarenta andares de barracas, escadas, cabos e roupa estendida, sem parede exterior. De qualquer varanda vê-se o nevoeiro do Fundo a subir. Os Coristas vivem no fundo, onde o som é melhor. As pessoas não olham para ti; escutam.

**Prompt**
```text
vertical cyberpunk slum inside a huge ventilation shaft, stacked makeshift homes, exposed stairs, cables and laundry lines, fog rising from below, sparse magenta light, no outer wall, no people, cinematic concept art, 16:9
```

---

### 10 · A Forja
**N5–N7 · Consórcio · a indústria**

![[setor-10-forja.jpg|560]]

O setor industrial: tratamento de água, energia e a Refinaria. Tubos do tamanho de casas, vibração baixa constante, luzes de emergência âmbar, vapor. Os operários usam fatos mais velhos do que eles. É o único sítio onde o Consórcio e os Coletores partilham um corredor — e nenhum dos dois olha para o outro.

**Prompt**
```text
cyberpunk industrial refinery interior, massive pipes, steam, amber warning lights, grated walkways, wet metal, huge tanks, no people, cinematic concept art, 16:9
```

---

### 11 · A Ferida
**N6–N7 · ninguém · a quarentena**

![[setor-11-ferida.jpg|560]]

O setor que colapsou na Purga. O chão desapareceu; a Fenda vê-se através dele. O ar dobra; os sons chegam atrasados; o betão volta a crescer na direção errada. Oficialmente em quarentena. Na prática, é o único sítio onde se pode olhar para a Fenda sem as câmaras do Consórcio. Há fitas de perigo, mas ninguém as repõe.

**Prompt**
```text
collapsed cyberpunk sector, broken concrete floor opening onto a glowing pale blue fissure, floating dust, impossible geometry, concrete growing in wrong directions, cold light from below, quarantine tape, no people, cinematic concept art, 16:9
```

---

### 12 · O Arquivo
**N1–N3 · Consórcio · a memória**

![[setor-12-arquivo.jpg|560]]

Os backups do Registo: um edifício sem janelas, cheio de corredores frios, a 12 °C. O ficheiro de cada cidadão está aqui, em fita, duas vezes. O escritório do Avaliador fica no topo e não tem porta — só uma fila. O ar é seco e sabe a pó. Ao fundo de cada corredor há uma lâmpada azul e um som de ventoinha.

**Prompt**
```text
endless dark data archive, cold blue server aisles, magnetic tape libraries, condensation, a single lit desk at the far end, no people, cyberpunk, cinematic concept art, 16:9
```

---

## Setor 07 — o mapa

O 07 é o único setor jogável da v1. É uma rua principal de 400 metros, do Portão até às escadas do N7, com duas filas de edifícios de cada lado. Tudo o que o jogador precisa está a menos de dois minutos a pé.

```text
              [ PORTÃO ]  <- soldado há 78 anos
                   |
     Rua da Boca (a chuva corre para o meio)
                   |
     +-------------+-------------+-------------+
     |  ESTAÇÃO    |   MERCADO   |   PÁTIO     |
     |  DE REGISTO |   DA CHUVA  |   DAS GARRAS|
     +-------------+-------------+-------------+
     |  O ÚLTIMO   |   A RETÍFICA|   OFICINA   |
     |  TURNO      |   (Dr. Lim) |   ZERO      |
     +-------------+-------------+-------------+
                   |
             escadas para o N7
```

| Lugar | O que é | Onde entra no jogo |
|---|---|---|
| Estação de Registo | A primeira cena; o posto do Ato I | Criação, contratos, giros |
| Mercado da Chuva | O mercado negro | Armas, implantes, mnes |
| O Último Turno | O bar da Mara Vex | Fixer, história, rumores |
| A Retífica | A clínica do Dr. Lim | Re-atribuição, cura, cyberpsicose |
| Oficina Zero | Garagem dos estafetas Synth-kin | Frente Sem Nome, rotas |
| Pátio das Garras | O pátio do gang | Contratos, renda, medo |

> Os cartões completos de cada um estão em [[Locais Importantes]].

---

## Luz e matéria

Regras para quem desenha ou gera a cidade:

| Regra | Valor |
|---|---|
| **Luz horizontal** | Néon da Bucha, a 2–4 m do chão; as caras são iluminadas de lado |
| **Luz vertical** | Só no Fundo: a Fenda ilumina de baixo para cima |
| **Luz nenhuma** | A Coroa é toda fluorescente; não há sombras duras |
| **Água** | Todo o plano horizontal reflete. Se não reflete, não é Chromehaven |
| **Preto** | Nunca `#000000`: `#0A0C10` com azul |
| **Branco** | Nunca `#FFFFFF`: `#E8ECF2` |
| **Magenta** | Aviso, Ruído, perigo. Nunca decoração |
| **Escala** | Gente pequena, arquitetura grande. A cidade não se baixa para ti |
| **Tubos e cabos** | Cada um tem uma função. Nada de "cyber" decorativo |

### Paleta por nível

| Nível | Base | Acento | O que nunca aparece |
|---|---|---|---|
| **N0** | `#E8ECF2` · `#C9D3DF` · `#11151C` | Ciano `#5FD4E8` (só linhas) | Néon, sujidade, gente a correr |
| **N1–N3** | `#2A3140` · `#5FD4E8` a 20% | Âmbar `#F0B24A` (comércio) | Ferrugem, esgoto a céu aberto |
| **N4–N6** | `#1A1F28` · `#11151C` | Âmbar `#F0B24A` · Magenta `#E85FA8` | Mármore, silêncio |
| **N7** | `#0A0C10` · `#11151C` | Ciano da Fenda `#5FD4E8` · Violeta `#A98BF5` | Luz do dia, publicidade |

---

## Prompt base

Os prompts dos setores já estão completos. Para um sítio novo, usa este bloco como base:

```text
cinematic concept art, semi-realistic cyberpunk arcology, near-black blue shadows, cold cyan neon, sparse magenta, amber highlights, wet reflective surfaces, volumetric fog, anime-serious tone, 35mm, no text, no logos, no watermark, 16:9
```

**Negativos** (cola no campo *negative prompt*, se o gerador tiver):

```text
text, letters, logo, watermark, cartoon, chibi, bright daylight, clean utopia, lens flare, oversaturated, fisheye, deformed hands, extra limbs
```

> **Truque:** para uma imagem de **distrito**, pede um plano geral com uma figura minúscula para dar escala. Para uma imagem de **sítio**, pede um plano médio à altura dos olhos. Para um **cartaz de facção**, pede 2:3 e nada de gente.

---

## Ligações

- [[Locais Importantes]] — os sítios concretos, um cartão cada
- [[Facções]] — quem manda e porquê
- [[Lore e Mundo]] · [[Historia-Enredo]] · [[Visão Geral]]
- [[Menu Principal]] — o hub e o terminal do 07
- [[Referências Visuais]] — a régua de UI e paleta

---

## Decisões por fechar

- [ ] A planta é de **fatias** (proposto) ou de **anéis concêntricos**?
- [ ] O **mapa** fica como planta de um nível, ou desenha-se também um **corte** da arcologia? (o mapa atual lê-se como cidade aberta)
- [ ] O Setor 07 é a **única** boca ou há portões secundários selados noutros setores?
- [ ] **A Agulha** é o Registo, ou o Registo é só um departamento dentro dela?
- [ ] O Fundo tem teto? (proposto: sim, e é a última laje antes da Fenda)
- [ ] Há **fora** da cidade? (liga a [[Lore e Mundo#Decisões por fechar]])
