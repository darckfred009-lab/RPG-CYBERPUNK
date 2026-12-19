---
status: rascunho
tags:
  - chromehaven
  - sistema-de-personagem
  - arte
atualizado: 2026-12-14
---

# Aparência (R6 + regras)

> **Decisão de arte:** a cara não é geometria nem vector. É **pintura em PNG** — várias camadas de imagem coladas à frente da cabeça, como num anime. A pele vem do corpo; a tinta vem de nós.

---

## Regras de corpo (R6)

| Regra | Valor |
|---|---|
| **Rig** | **R6** (não R15) — silhueta limpa, animações legíveis, cabeça previsível |
| **Escala do avatar** | Desligada (sem `BodyHeightScale`) |
| **Cabeça** | `SpecialMesh` tipo Head, escala **1.25** — a placa da cara acompanha |
| **Rosto Roblox** | **Removido** (qualquer `Decal` na cabeça é destruído) |
| **Tronco** | **Masculino** ou **Feminino**, conforme o género escolhido na criação |
| **Pele** | Tom **sorteado** dentro da gama racial × `BodyColors` do avatar |
| **Roupa** | `Shirt` / `Pants` do avatar mantidos |
| **Cabelo** | **Do avatar** (acessório); o **cabeleireiro** do hub troca cor/corte |
| **Acessórios de rosto** | Óculos, bigodes, máscaras do avatar são **removidos** (conflituam com a cara PNG) |
| **Género** | Masculino / Feminino — muda o tronco e o pool de olhos |

### Tronco por género

- **Masculino:** tronco R6 clássico.
- **Feminino:** tronco R6 mais estreito (mesh clássico de torso feminino).
- **Implementação:** aplicar via `CharacterMesh`/mesh do torso; se o asset não estiver disponível, fallback com `SpecialMesh` bloco escalado (0.9 em X). *Validar no Studio.*

### Ordem de montagem

1. Limpar a cabeça (decals e placas antigas).
2. Aplicar o **tronco** do género.
3. Sortear e aplicar o **tom de pele** dentro da gama racial.
4. Montar a placa da cara (weld) + `SurfaceGui`.
5. Aplicar as camadas PNG (ver abaixo).
6. Colorir o cabelo com a cor sorteada.
7. Aplicar marcas raciais (camadas extra).
8. Aplicar disfarces (itens) por cima, se existirem.

---

## A cara em PNG

### Placa

| Propriedade | Valor |
|---|---|
| Nome | `ChromeFacePlate` |
| Tamanho | 98% da cabeça (largura × altura), **0.04** de espessura |
| Posição | à frente do mesh da cabeça (compensar o 1.25) |
| Colisão | desligada (CanCollide/CanTouch/CanQuery = false) |
| Transparência | **1** (a placa é invisível; o `SurfaceGui` desenha) |
| Canvas | **256 × 128**, `FixedSize` |
| Iluminação | `LightInfluence = 0` (a cara não escurece com a cidade) |

### Camadas (ZIndex)

| Ordem | Camada | Conteúdo |
|---|---|---|
| 1 | **Íris** | base dos olhos; cor sorteada |
| 2 | **Extra** | implante óptico, sinal, cicatriz, circuito |
| 3 | **Olhos fechados / abertos** | par PNG; alterna na piscada |
| 4 | **Sobrancelhas** | cor = cabelo escurecido 35% |
| 5 | **Nariz** | — |
| 6 | **Boca** | — |

> As sete camadas e a geometria de cada peça estão em [[Exemplos de Rosto#10 · Camadas]]. A régua visual dos olhos, do nariz e da boca vem de cinco caras de anime cyberpunk (Edgerunners, Psycho-Pass).

### Catálogo e género

| Parte | Estilos | Nota |
|---|---|---|
| **Olhos** | almond, sharp, round, lidded, wide | **Masculino:** sharp, lidded + **wide** (neutro) · **Feminino:** almond, round + **wide** (neutro) |
| **Sobrancelhas** | straight, arched, thick, slanted | Neutras — iguais para os dois géneros |
| **Nariz** | dot, line, v | Neutro |
| **Boca** | neutral, stern, smirk, small, open, flat | Neutra |
| **Extras** | none, implant, mole, scar, tattoo | Neutro |

> **Nomes na UI:** Amêndoa, Afiado, Redondo, Caído, Aberto · Direita, Arqueada, Grossa, Inclinada · Ponto, Linha, V · Neutra, Séria, Sorriso torto, Pequena, Aberta, Plana · Nenhum, Implante óptico, Sinais, Cicatriz, Circuito.

### O que o giro sorteia (separadamente)

Um **GIRAR** sorteia, cada um com o seu próprio RNG:

1. **Olhos** (do pool do género)
2. **Sobrancelhas**
3. **Nariz**
4. **Boca**
5. **Extra**
6. **Cor de íris**
7. **Cor de pele** (dentro da gama racial)
8. **Cor de cabelo**

> Não há escolha individual: é um botão único que re-sorteia tudo. **Nada de barra de customização.**

### Animação

| Animação | Regra |
|---|---|
| **Piscada** | a cada **2,2–6,8 s**; fecho de **0,07–0,12 s** |
| **Piscada dupla** | 16% de chance, logo a seguir |
| **Micro-movimento da íris** | a cada **1,8–5,5 s**, ±1,2% horizontal e ±0,8% vertical |
| **Respiração da placa** | **não entra na v1** |

> A cara é **determinística** a partir de `Look.FaceSeed`. Mudar um estilo não altera os outros: a semente sorteia a base, o `Style` só substitui a peça escolhida.

---

## Gamas de pele (sorteadas por raça)

O rosto PNG é line art, por isso funciona com qualquer tom. O tom **não** é escolhido à mão — é sorteado dentro da gama da raça.

| Raça | Tons | RGB indicativo |
|---|---|---|
| **Humanos** | 6 naturais | (241,206,178) · (224,177,138) · (198,143,105) · (161,110,77) · (120,79,55) · (86,56,40) |
| **Chrome-Blood** | 3 frios/pálidos | (206,216,224) · (190,203,214) · (176,190,202) |
| **Pureblood** | 4 naturais uniformes | (241,214,192) · (228,196,170) · (212,178,150) · (196,160,132) |
| **Hollowed** | 3 cinzentos | (166,168,170) · (150,152,155) · (134,136,139) |
| **Synth-kin** | 4 sintéticos | (232,226,218) · (214,206,196) · (196,186,174) · (172,162,150) |
| **Riftborn** | 2 pálidos | (214,226,232) · (200,214,222) |

Ao **girar a raça**, a pele é re-sorteada dentro da nova gama; o resto da cara mantém-se.

---

## Marcas raciais

### Na v1 — camadas
- **V1:** as marcas são **camadas** (GUI na cara + decals no corpo). Sem modelos 3D por agora.
- **Futuro:** podem passar a **modelos 3D** (brincos, placas, veias em relevo).

| Raça | Marcas |
|---|---|
| Chrome-Blood | veias prateadas no pescoço/pulsos; reflexo metálico nos olhos |
| Pureblood | pele sem cicatrizes; marca de linhagem no ombro |
| Hollowed | olhos opacos; pele cinzenta; movimento com atraso |
| Riftborn | sombra desalinhada; pupilas erradas; cabelo que não assenta |
| Synth-kin | anel de luz na íris; costura na nuca; marca de fábrica no pulso |
| Humanos | nenhuma |

### Esconder as marcas (itens de inventário)

As marcas são **visíveis por defeito**. Esconder exige **itens**:

| Item | Esconde | Notas |
|---|---|---|
| **Luvas** | veias dos pulsos, marca de fábrica | — |
| **Lentes escuras** | olhos (Hollowed, Riftborn, anel de luz) | — |
| **Maquilhagem de base** | tom cinza, veias faciais | consome-se; dura 1 dia de jogo |
| **Gola alta / capuz** | pescoço e nuca | — |
| **Camuflagem de pele** | **todas** as marcas visíveis | item raro; dura 2 h |
| **Máscara facial** | tudo | chama atenção (−PRE) |

Regras:
- Esconder marcas **muda checks sociais** (portas que se abrem/fecham), mas **nunca** muda os modificadores de combate da raça.
- **Coristas** e **scanners do Consórcio** veem através de disfarces (VON alta resiste).
- Os disfarces são **itens de inventário** — encontrados, comprados ou dados por facções.

---

## Cabelo e cabeleireiro

- O cabelo vem **sempre do avatar** (acessório de cabelo).
- A **cor** é sorteada no giro de aparência (e pode ser mudada no cabeleireiro).
- **Cabeleireiro do hub:** troca a **cor** e o **corte** (troca o acessório por outro do catálogo), a custo de Chrome.

---

## Limites técnicos (para o programador)

1. **Uma** placa e **um** `SurfaceGui` por personagem — nunca recriar por frame.
2. Sete `ImageLabel` no máximo (íris, extra, aberto, fechado, sobrancelha, nariz, boca).
3. `ZIndexBehavior = Sibling` para a ordem ser previsível.
4. `ResamplerMode = Default` — os PNG já são desenhados com supersampling 4× (Assets/gen_faces.ps1).
5. Piscar = trocar `Visible` entre os dois PNGs (não trocar `Image` — evita flicker).
6. Destruir a placa ao morrer/respawnar e voltar a aplicar no `CharacterAdded`.
7. Cabelo: pintar `Handle.Color` e `SurfaceAppearance.Color` (quando existir).
8. Tronco feminino: aplicar antes da placa (não afeta a cabeça).

---

## Ligações

- [[Criação de Personagem]] · [[Lista de Raça]]
- [[Sistema de Implantes]] · [[Mecânicas de Combate]]
- [[Criação de Personagem (UI)]] · [[HUD]]
- [[Exemplos de Rosto]] — todas as peças desenhadas (folhas 01–10)

---

## Decisões fechadas

- [x] **Sem respiração da placa** na v1.
- [x] **Marcas raciais como camadas** na v1 (modelos 3D no futuro).
- [x] **Cabelo sempre do avatar**, com **cabeleireiro** no hub.
- [x] **Disfarces são itens de inventário.**
- [x] **Género existe:** tronco masculino/feminino; olhos masculinos+neutros / femininos+neutros.
- [x] **Cor de pele e cor de cabelo são sorteadas separadamente.**

## Decisões por fechar

- [ ] O tronco feminino usa mesh clássico ou escala de `SpecialMesh`?
- [ ] O cabeleireiro troca **cor + corte** ou só a cor?
- [ ] As lentes escuras contam como acessório de rosto (bloqueado) ou são permitidas? *(têm de ser permitidas para o disfarce funcionar)*