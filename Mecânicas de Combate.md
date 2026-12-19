---
status: rascunho
tags:
  - chromehaven
  - combate
atualizado: 2026-12-14
---

# Mecânicas de Combate

> *"A cidade não te mata por seres fraco. Mata-te por hesitares."*
> — Mara Vex

Combate em terceira pessoa, **legível e com compromisso**: poucos botões, muita leitura. O jogador deve perder por uma decisão, não por não ver o que aconteceu.

---

## Pilares

1. **Legibilidade** — cada ataque tem um telégrafo claro e uma cor.
2. **Compromisso** — atacar tem custo; esquivar tem janela; curar não é instantâneo.
3. **Recursos** — stamina, Chrome e o recurso do estilo competem entre si.
4. **Cidade** — o combate acontece em becos, telhados e esgotos: espaço importa.
5. **Sem esponjas** — inimigos morrem em poucos golpes; o perigo vem do número e do ritmo.

---

## Controlos (PC)

| Ação | Tecla | Nota |
|---|---|---|
| Atacar leve | Botão esquerdo | Combo de 3–4 golpes |
| Atacar pesado | Botão direito | Custa stamina; quebra guarda |
| Esquivar | Shift | 0,25 s de invulnerabilidade |
| Bloquear / aparar | Ctrl (segurar) | Aparar = premir no momento certo |
| Mirar / lock-on | Q | Alterna alvo |
| Habilidade 1 | 1 | Do estilo |
| Habilidade 2 | 2 | Do estilo |
| Implante ativo | 3 | Se equipado |
| Item | 4 | Consumíveis |
| Correr | Shift (fora de combate) | — |

> Telemóvel: botões à direita + joystick à esquerda; esquiva com duplo toque.

---

## Recursos

| Recurso | Base | Regeneração | Gasto |
|---|---|---|---|
| **Vida** | 60 + VIG × 6 + nível × 4 | Fora de combate: VIG × 0,1%/s | Dano |
| **Stamina** | 50 + VIG × 3 + DES × 2 | 8/s após 0,8 s sem gastar | Esquiva, golpes pesados, corrida |
| **Chrome** | 20 + CIB × 0,4 doses | Não regenera em combate; recarrega no hub | Implantes, habilidades raciais |
| **Postura (inimigo)** | por arquétipo | Reset lento | Quebra com impacto/aparar |
| **Recurso de estilo** | 0–5/6/100 | Conforme o estilo | Habilidades do estilo |
| **Cyberpsicose** | 0–100% da tolerância | Desce fora de combate | Exceder a tolerância |

---

## Ações e janelas

| Ação | Custo | Efeito |
|---|---|---|
| **Golpe leve** | — | Dano normal; encadeia combo |
| **Golpe pesado** | 18 stamina | +50% dano, +quebra de guarda |
| **Esquiva** | 15 stamina | 0,25 s invulnerável; direção livre |
| **Bloqueio** | 5 stamina/s | −60% dano frontal; quebra se a stamina acabar |
| **Aparar** | 12 stamina | Janela de 0,15 s; atordoa o atacante 1 s |
| **Ataque em corrida** | 10 stamina | Investida curta |
| **Habilidade** | recurso do estilo | Ver [[Estilos de Luta]] |
| **Implante ativo** | 1 dose de Chrome | Ver [[Sistema de Implantes]] |

> **Regra de ouro:** um ataque pesado nunca deve ser "grátis". Se acerta, ganha o combate; se falha, abre 1 s de punição.

---

## Dano e mitigação

```
Dano = Dano da arma × (1 + Atributo × escala) × crítico × fraqueza × (1 − redução)
```

- **Crítico:** 1,5× (2× com traits/nós específicos).
- **Fraqueza:** +20% a +30% conforme o tipo (ver abaixo).
- **Redução de armadura:** 10% (leve) · 20% (média) · 30% (pesada).
- **Penetração:** subtrai à redução antes de aplicar (FOR em impacto, DES na lança, CIB em tecnologia).
- **Dano garantido mínimo:** 10% do dano bruto (nunca há imunidade total).

### Tipos de dano

| Tipo | Forte contra | Fraco contra |
|---|---|---|
| **Impacto** | armadura pesada, escudos, postura | alvos leves e móveis |
| **Corte** | carne, alvos sem armadura (sangramento) | armadura pesada (−15%) |
| **Perfuração** | armadura média (ignora 25%) | enxames |
| **Fogo** | alcance, alvos expostos | cobertura, corpo a corpo |
| **Tecnológica** | escudos energéticos, implantes | EMP, alvos com blindagem anti-energia |

---

## Estados

| Estado | Efeito | Como se limpa |
|---|---|---|
| **Sangramento** | 2–6 dano/s durante 3–6 s | Kit médico, trait, tempo |
| **Atordoamento** | Não age durante 0,8–1,5 s | Tempo |
| **Queimadura de Chrome** | 3 dano/s e +10% custo de implantes | Sair de combate ou dose neutra |
| **Ruído** | −15% precisão e −10% VON | Sair da área ou VON alta |
| **Medo** | Alvo recua/erra | VON, trait *Mente de Ferro* |
| **Corrosão** | −15% armadura durante 8 s | Tempo |
| **EMP** | Desliga implantes/drones 2–4 s | Tempo; Pureblood é imune |
| **Exposição** | +20% dano recebido durante 4 s | Tempo |

---

## Cyberpsicose em combate

- A barra enche com o **excesso** de tolerância e com as ativações feitas acima da margem (ver [[Cyberpsicose]]).
- **0–49%:** sem efeito; a partir dos 25% as veias ficam visíveis.
- **50–69% — Formigueiro:** −5% precisão, +5% dano tecnológico; tremor de câmara.
- **70–89% — Dissociação:** −10% precisão, +10% dano (o corpo compensa).
- **90–99% — Ruptura:** −15% precisão, +15% dano, −20 VON; não podes usar kits médicos.
- **100% — Sobrecarga:** durante 6 s o corpo age sozinho: ataques automáticos contra o alvo mais próximo (aliados incluídos se estiverem no caminho). Depois cai a 50% e fica **Exposto** 10 s.
- **Pureblood:** não acumula (sem implantes).
- **Hollowed:** acumula a 75% da velocidade.
- **Fora de combate:** a barra desce até ao **limiar pessoal** (`VON × 1,5 + CIB × 0,5`), nunca mais.

Ver [[Cyberpsicose]].

---

## Inimigos (arquétipos)

| Arquétipo | Comportamento | Dica |
|---|---|---|
| **Garra** (gangue) | Aproxima em grupo, ataca em 2 tempos | Aparar o 2.º golpe |
| **Coletor** | Lento, armadura média, agarra | Impacto quebra a guarda |
| **Drone** | Circunda, dispara, foge | Técnico ou arma de fogo |
| **Eco** | Copia o teu último movimento; imune a Ruído? | Dano de Riftborn/Hollowed |
| **Hollowed** | Não sente dor nem medo; lento mas teimoso | Fogo/corte contínuo |
| **Riftborn** | Teleporta curto; imprevisível | Fechar espaço, EMP |
| **Elite** | 1 telégrafo novo + resistência | Aparar ou quebrar postura |
| **Boss** | 2–3 fases, arena muda | Aprender, não trocar dano |

**Telégrafos (cores):**
- **Branco/azul** — bloqueável.
- **Vermelho** — não bloqueável (só esquiva).
- **Magenta** — Ruído/Estático (ignora armadura, fere VON).

---

## Encontros

- **Grupos:** 3–5 inimigos comuns; nunca 8 em simultâneo.
- **Elites:** 1 elite + 2 comuns.
- **Arenas:** becos, telhados, esgotos, refinarias. Terreno tem de oferecer **cobertura** e **linha de fuga**.
- **Sem friendly fire** na v1 (aliados de facção são raros).
- **Co-op:** não existe na v1.

---

## PvP (opcional)

- **Arena do 07** (a partir do nível 25).
- **Stats normalizados** por bracket (1–19 · 20–34 · 35–49 · 50+): atributos e armas escalam para um teto do bracket.
- **Sem Chrome consumível:** implantes ativos têm usos fixos por combate.
- Recompensa: Chrome, reputação da arena, cosméticos — **nunca** armas exclusivas de poder.

---

## Morte e recuperação

| Situação | Resultado |
|---|---|
| **Vida a 0 em contrato** | Vais à clínica do 07; perdes **5% do Chrome**; contrato falha |
| **Vida a 0 na história** | Ponto de controlo; sem penalização |
| **Aliado/refém** | Pode ser estabilizado com kit (não há revive de jogador na v1) |

> Não há "downed" para o jogador sozinho: a morte é direta e barata — o custo é o contrato e a deslocação.

---

## Alvos de balanceamento

| Métrica | Alvo |
|---|---|
| Inimigo comum | 3–5 golpes |
| Elite | 15–25 s |
| Boss | 2–4 min |
| Esquiva | 0,25 s de i-frames |
| Aparar | 0,15 s de janela |
| Stamina | 2 esquivas seguidas + 1 pesado |
| Combate médio | 20–40 s |

---

## Loop de combate (exemplo)

```
Ver (telégrafo) → Decidir (aparar / esquivar / quebrar) →
Gastar (stamina ou recurso de estilo) →
Punir (pesado / habilidade) →
Reposicionar (distância ideal) → Repetir
```

---

## Ligações

- [[Armas]] · [[Estilos de Luta]] · [[Atributos]]
- [[Lista de Raça]] · [[Traits]] · [[Sistema de Implantes]]
- [[Cyberpsicose]] · [[HUD]]

---

## Decisões por fechar

- [ ] Esquiva tem 0,25 s de i-frames ou 0,35 s?
- [ ] Aparar deve atordoar **sempre** ou só em ataques pesados?
- [ ] O PvP entra na v1 ou fica para a Cidade Grande?
- [ ] O dano de fogo escala com DES ou fica fixo por tier? *(ver [[Armas]])*
- [ ] A Sobrecarga (cyberpsicose a 100%) deve poder matar aliados/NPCs?
