
# Documento de Design — Núcleo Profundo · Protocolo de Contenção

> **Versão 0.16 — documento vivo.** A partir desta revisão o documento reflete o **protótipo efetivamente implementado** em `index.html`, não apenas a intenção de design. Decisões travadas: 🔒. Ainda em aberto: ❓.
>
> **O que mudou na v0.16:** a voz de lançamento (síntese de fala) foi **removida** — variava demais entre navegadores. Os cards de melhoria de nível agora aparecem **sempre em 5** (antes era 4 ou 5).

## 1. Conceito em uma frase

Um **run-based incremental de ação 2D top-down**: você faz uma run ativa de combate, morre, gasta o que ganhou em upgrades permanentes, e volta mais forte — descendo cada vez mais fundo por uma megaestrutura industrial corrompida, desbloqueando moedas, árvores de habilidade e regiões novas ao longo do caminho.

**Referências de família:** Increlution, NGU Idle, as zonas de aventura de idle RPGs — mas com uma run *ativa* (mouse + teclado, mira e esquiva), não automática.

## 2. Os dois loops (a máquina)

O jogo inteiro é dois loops encaixados. **A run é o teste; a meta é o jogo.**

**Loop interno — a run:** você entra na profundidade atual com a build permanente que já tem. Enfrenta fases cada vez mais duras, coletando moedas e sucata, até **morrer**. Quanto melhor a build, mais fundo você chega.

**Loop externo — a meta:** ao morrer você **mantém tudo que coletou**. Gasta nas árvores (potência) e na loja de armas (opções). A próxima run começa mais forte.

**A regra de ouro 🔒:** toda run, mesmo falhada, deixa algo permanente. Nunca se volta de mãos vazias.

**A "virada":** as primeiras runs batem num muro rápido. Cada upgrade estica o muro. Alcançar uma profundidade nova pela primeira vez a desbloqueia permanentemente (nova moeda + nova árvore), e o ciclo recomeça num tier mais alto.

## 3. Estado técnico do protótipo

- **Um único arquivo `index.html`** — HTML + CSS + JavaScript puro, canvas 2D `1280×720`. Sem engine externa, sem build. Resolve o ❓ de engine do documento antigo: **o slice roda em navegador**.
- **Save automático** em `localStorage` (chave `nucleo-profundo-v1`), com fallback em memória. Reset disponível nas Configurações.
- **Áudio** sintetizado via WebAudio (osciladores + ruído); volume ajustável, tecla **M** silencia.
- **Identidade Sentinel:** o jogador é a plataforma SNT-NN (número da run). Telas de terminal digitadas no boot e na morte. *(A locução por síntese de fala foi removida na v0.16.)*

## 4. Gameplay da run (momento a momento)

**Alvo de sensação 🔒:** desafiador mas justo. Os stats carregam a maior parte da sobrevivência; a skill do jogador é o multiplicador em cima.

**Controles (implementados):**

| Tecla | Ação |
|---|---|
| **WASD** | Movimento |
| **Mouse** | Mira |
| **Botão esq.** | Atirar |
| **Botão dir.** | Golpe de êmbolo (melee em raio à frente) |
| **Espaço** | Esquiva (i-frames + impulso) |
| **Q** | Granada (se adquirida) |
| **1–4** | Trocar arma (se possuída) |
| **P** | Pausa · **M** som |

**Arena fechada 🔒:** spawns vêm dos quatro lados; o jogador pode ser encurralado de propósito.

**Anti-kiting 🔒:** três defesas juntas — (1) arena fechada, (2) inimigos à distância sempre presentes na composição + inimigos que aceleram +3%/fase, (3) o sistema de calor.

## 5. Sistema de calor (o "Icor")

O gancho de skill principal. A arma esquenta ao atirar e esfria quando parada.

**Regra que impede a frustração 🔒:** superaquecer **nunca** remove o controle — só encarece a escolha. Implementação atual (`heatFactor`): abaixo do **limiar** de calor a arma é plena; do limiar até o teto (100) a eficiência cai progressivamente (cadência e dano), mas **nunca chega a zero**. Atirar no vermelho é ineficiente, não impossível.

**Limiar vs. teto (v0.18):** a marca amarela da HUD é o limiar (padrão **60%**). A melhoria **Câmara Ampla** agora **empurra o limiar pra frente** (+12/+24/+30%), em vez de aumentar o teto — a zona segura cresce visivelmente e a marca anda pra direita. A penalidade de superaquecimento ainda pode ser suavizada pela melhoria Tolerância Térmica.

**Válvula de resfriamento: o melee 🔒** — o golpe de êmbolo **resfria a arma ao acertar** um inimigo (não ao errar). Cria a decisão constante: *recuo atirando e deixo esquentar, ou entro na faca pra resetar o calor?*

**Outros resfriamentos:** abate com o nó "Ciclo térmico" resfria; a melhoria de nível "Refrigeração por impacto" tier 3 zera metade do calor atual; recâmara dupla dá chance de disparo sem custo de calor.

## 6. Arsenal — armas (o eixo horizontal)

Compradas com **sucata**. Nenhuma é a melhor em tudo 🔒.

| Arma | Nome no jogo | Domina | Sofre | Custo |
|---|---|---|---|---|
| **Pistola** | PISTOLA DE ARCO | Coringa equilibrado | Sem picos | inicial |
| **Escopeta** | FRAGMENTADORA | 7 balins, cone largo de perto | Queda de dano à distância (falloff) | 220 sucata |
| **Metralhadora** | AGULHADOR | Dano contínuo altíssimo | Esquenta muito rápido (hard mode de calor) | 290 sucata |
| **Sniper** | LANÇA FERROVIÁRIA | Perfura tudo alinhado (pierce) | Fraca contra enxame espalhado | 160 sucata |

**Upgrades por arma (sucata):** cada arma comprada vira um menu expansível no Arsenal com 2 upgrades próprios (ex.: pistola → dano/cadência; escopeta → dispersão/nº de balins; agulhador → calor/dano; sniper → dano/cadência).

**Granada (slot separado, tecla Q) 🔒:** consumível com cargas e recarga, comprada por 220 de sucata. Explosão em área. Upgrades: 2ª carga, +dano, -recarga.

## 7. Inimigos (arquétipos e papéis)

Nove arquétipos implementados, distribuídos por pesos que mudam com a profundidade (`pickEnemyType`):

| Arquétipo | Tier | Moeda | Entra | Papel |
|---|---|---|---|---|
| **Corredor** (runner) | 0 | c1 | 1 | Melee rápido; o perigo é o volume |
| **Enxame** (swarm) | 0 | c1 | 1–2 | Melee pequeno que vem em grupo; **mais rápido que o jogador** (v0.20), perigo é o cerco |
| **Atirador** (shooter) | 0 | c1 | 1 | Dano à distância; pune ficar parado |
| **Bombardeiro** (bomber) | 0 | c1 | 3 | Corre e detona em área (telegrafado) |
| **Brutamontes** (brute) | 1 | c2 (+c1) | 2 | Muito HP e dano; prioridade de alvo |
| **Artilheiro** (gunner) | 1 | c2 (+c1) | 2 | Ranged pesado com strafe |
| **Lançadora** (launcher) | 1 | c2 (+c1) | 4 | Dispara mísseis |
| **Aberração de elite** (elite) | 2 | c3 (+c2) | 4 | Tanque profundo; dropa núcleos |
| **Forja Ambulante** (forge) | 2 | c3 (+c2) | **6** | Tanque lento com aura de calor; ataca sua gestão de calor |
| **Tecelã Corrompida** (weaver) | 2 | c3 (+c2) | **7** | Suporte resistente; cura aliados por filamento — alvo prioritário |

**Forja Ambulante (v0.18, aura reforçada na v0.21):** projeta uma aura na qual sua arma **esquenta bem mais rápido e esfria muito mais devagar** (e ganha calor passivo forte). Não te mata no toque — te obriga a entrar de êmbolo (que resfria) ou esquivar e reposicionar em vez de campear atirando. Ao morrer, rompe num jorro de calor telegrafado. Dá propósito direto à melhoria Câmara Ampla (limiar maior = mais margem na aura).

**Tecelã Corrompida (v0.18):** mantém distância e lança um filamento de cura no aliado ferido mais próximo, regenerando-o. Tem bastante vida (não é frágil), então a decisão é de **prioridade de alvo**: cortar o filamento matando-a antes de gastar munição no tanque que ela sustenta. Sniper (perfura) e tiro guiado brilham aqui.

**Amarra chave 🔒:** o inimigo que dropa a moeda superior é o que exige a build que ela compra. Caçar a moeda e ficar mais durão são a mesma ação.

### Inimigos corrompidos (v0.19)

Qualquer inimigo normal pode nascer **corrompido** durante o jogo (não é exclusivo de boss). Têm aparência distinta (halo pulsante roxo/verde + núcleo), **+50% de vida**, dropam mais, e ganham um comportamento novo. Chance de spawn (v0.20): **3% na fase 1, +3% por fase**, com teto de 60% para sempre sobrar inimigo normal (ex.: fase 5 = 15%, fase 10 = 30%).

| Corrupção | Base | Comportamento |
|---|---|---|
| **Ceifador** | melee | Alcance de ataque maior (estilo êmbolo), ataca ~2× mais rápido, move ~14% mais rápido |
| **Fuzileiro** | atirador | Dispara uma rajada de 3 em leque — "leia o padrão" em vez de "esquive uma bala" |
| **Franco-atirador** | atirador | A linha-laser **segue você** durante o telegrafe e só **trava nos últimos ~0,15s**, forçando esquiva no tempo certo; tiro rápido e forte. **Sempre nasce em par** (v0.21) |
| **Semeador** | bombardeiro | A explosão deixa uma **poça de corrupção persistente (~4s)** que fere você e nega espaço |
| **Fragmentador** | bombardeiro | Ao explodir, cospe 6 projéteis radiais — a morte vira um segundo perigo |
| **Aríete** | brutamontes | Faz investidas telegrafadas periódicas (mini-guardião) |
| **Reator instável** | brutamontes | Explode numa área grande ao morrer — matá-lo perto de você é risco |
| **Sustentador** | genérico | Aura que regenera aliados próximos (12% da vida máx/s, v0.20) — vira alvo prioritário |
| **Fantasma** | genérico | Pisca (teleporte curto) a cada ~1s (v0.20) — muito difícil de acertar |

O Ceifador, Sustentador e Fantasma podem aparecer sobre vários tipos-base; os demais estão amarrados à sua família (melee/atirador/bombardeiro/brutamontes).

## 8. Guardiões de fim de fase (bosses)

Cada fase termina num guardião. **4 tipos que rotacionam a cada 2 níveis:**

| Guardião | Gimmick |
|---|---|
| **GUARDIÃO** | Padrão de investida/tiro |
| **CUSTÓDIO BLINDADO** | Escudo cinético imune a projéteis — **só o êmbolo rompe** |
| **ENXAMEADOR** | Invoca lacaios |
| **ARTILHEIRO ORBITAL** | Padrão de tiro em espiral/orbital |

HP escala com a profundidade (v0.19: **guardiões mais duros**). Ao ser neutralizado: cura total do jogador, drop de moedas por tier, e **oferta de card de habilidade** (ver §11).

**Escolta do guardião (v0.19, reforçada na v0.21):** o boss não vem mais sozinho. Entram **6 inimigos leves** junto e, durante a luta, a arena é **reabastecida** com poucos inimigos de tempos em tempos. O objetivo é impedir que o jogador ignore a arena e foque só o boss.

## 9. Economia — moedas

Cada moeda é uma **intenção** 🔒 (nomes revisados na v0.19):

| Recurso | Origem | Propósito |
|---|---|---|
| **Metal** (scrap) | Mapa + drop ocasional (~32% dos abates) | **Opções** (horizontal): armas, granada e upgrades de arma |
| **Sucata** (c1) | Inimigos tier 0 | Árvore 1 (custo +25% na v0.19) |
| **Componentes** (c2) | Inimigos tier 1 (fase 2+) | Árvore 2 + nós avançados da Árvore 1 |
| **Núcleos** (c3) | Elites tier 2 (fase 4+) | Árvore 3 + gateway da Árvore 2 |

> Nota: antes da v0.19, c1 se chamava "sucata de sentinela" e o scrap "sucata bruta". Agora c1 é só **sucata** e o scrap é **metal**.

## 10. Árvores de habilidade

Três árvores implementadas, cada uma gasta a moeda do seu tier:

**Árvore 1 — PROTOCOLO OFENSIVO (c1):** dano composto, cadência, crítico (chance/dano), integridade, velocidade, coleta, dissipador de calor, ciclo térmico. Nó especial **Estilhaço** (abates explodem em fragmentos radiais). **Gateway "Núcleo instável"** (custa 1× c2) destrava o **keystone Projétil Duplo** — a arma passa a disparar 2 projéteis.

**Árvore 2 — PROTOCOLO VITAL (c2):** integridade, regeneração, placa ablativa (redução de dano), dano/resfriamento do êmbolo, recarga de esquiva, sanguessuga, protocolo de pânico (invulnerável abaixo de 30%). **Gateway "Selo profundo"** (custa 1× c3) destrava o **keystone Drone de Escolta**.

**Árvore 3 — PROTOCOLO AUXILIAR (c3):** dano/cadência do drone, núcleo ofensivo (multiplica tudo), chassi, extrator. **Gateway "Baia de acoplagem"** (v0.20: **120 núcleos**) libera comprar um **segundo drone** no Arsenal.

**Matemática 🔒:** aditivo dentro da categoria, multiplicativo entre categorias. O dano da Árvore 1 é composto (cada nível multiplica o dano atual); o "Núcleo ofensivo" da Árvore 3 multiplica o total.

**Custo por tier (v0.17):** moedas de tier superior custam mais — nós de **c2 ×1,4** e **c3 ×1,6** (`COIN_COST_MUL`). Nós de *gateway* ficam de fora do multiplicador para não travar o bootstrap entre árvores.

## 11. Habilidades de boss (cards raros)

Ao derrotar um guardião, o jogo oferece **3 cards** de um pool de **13 habilidades** (`ABILITIES`). São escolhas de run: **perdidas ao morrer**, sem repetir na mesma run. Agrupadas por tipo (`group`) para não oferecer duas do mesmo tipo de bala ao mesmo tempo.

Exemplos: tiro incendiário / corrosivo / elétrico / guiado / ricochete (grupo *ammo*); armadura Tesla e núcleo de vingança (*body*); êmbolo estendido e sobrecarga (*melee*); passo de fase (*dodge*); frenesi (*risk*); colheita (*econ*); drone de apoio (*drone*).

**Habilidades de dano por contato (revisadas na v0.17):**

- **Armadura Tesla:** ao encostar em você, o inimigo leva **20% da vida máxima de uma vez** (não mais dano contínuo). Só descarrega novamente se ele se afastar e tocar outra vez — recompensa deixar o inimigo colidir, recuar e colidir de novo.
- **Passo de fase:** a esquiva que atravessa um inimigo dá **20% da vida máxima dele de uma vez** (uma vez por inimigo por esquiva).
- **Tiro guiado (v0.21):** curva **sempre em direção ao cursor**, para o jogador focar um inimigo específico (a versão que auto-mirava alvos foi revertida). Enquanto a habilidade está ativa, o **alcance dos disparos é dobrado**. Os dois projéteis do Projétil Duplo saem levemente separados só para não nascerem colados.

## 12. Melhorias de nível (cards sóbrios)

A cada **meia fase** o jogador **sobe de nível** e escolhe entre **cards de melhoria** (`UPGRADES`, pool de **20**). Também são de run — **perdidas ao morrer**.

- **v0.16: sempre 5 cards são oferecidos** (limitado ao que ainda não está no máximo).
- Até **3 tiers** por melhoria, com o 3º tier costumando adicionar um efeito extra além do número.
- Categorias: MOBILIDADE, CALOR, DISPARO, ÊMBOLO, UTILIDADE.

Visual: os cards de melhoria são sóbrios/teal; os cards de boss são raros (moldura, brilho, fundo animado).

## 13. Progressão de fases

Descida contínua 🔒. `phaseQuota = 12 + 7·d` inimigos por fase; HP dos inimigos `×(1 + 0,4·(d−1))`; velocidade +3%/fase; e o dano do jogador ganha +10%/fase de profundidade para compensar. **A partir da fase 5, o dano dos inimigos escala +15%/fase além da 4** (`enemyDmgMul`), para manter o aperto letal nas profundidades.

| Fase | Composição (pesos) | Marco |
|---|---|---|
| 1 | Corredor + Atirador | — |
| 2 | + Brutamontes/Artilheiro | Componentes (c2) aparecem |
| 3 | Brutamontes/Artilheiro/Bombardeiro | Árvore 2 viável |
| 4 | + Elite + Lançadora | Núcleos (c3) aparecem |
| 5 | Elite domina, tiers repetem subindo | Árvore 3 |
| 6 | + Forja Ambulante (aura de calor) | Aperta a gestão de calor |
| 7+ | + Tecelã Corrompida (cura aliados) + dano dos inimigos escalando | Prioridade de alvo vira decisão |

## 14. Persiste vs. reseta

| Persiste | Reseta a cada run |
|---|---|
| Nós de árvore, armas/granada e seus upgrades, moedas/sucata acumuladas, árvores desbloqueadas, recordes | Posição/HP, calor, profundidade, inimigos, **habilidades de boss**, **melhorias de nível** |

## 15. Diagrama do fluxo (Mermaid)

```mermaid
flowchart TD
    Start([Início da run]) --> Combat[Combate na arena fechada]
    Combat --> Heat{Gerenciar calor}
    Heat -->|Atirar| Shoot[Dano à distância, arma esquenta]
    Heat -->|Melee| Melee[Dano em raio, resfria ao acertar]
    Heat -->|Esquiva| Dodge[i-frames + impulso]
    Shoot --> Loot[Coleta moedas + sucata]
    Melee --> Loot
    Dodge --> Combat
    Loot --> Half{Meia fase?}
    Half -->|Sim| LvUp[Sobe de nível: 5 cards de melhoria]
    LvUp --> Combat
    Half -->|Não| Boss{Fim da fase?}
    Boss -->|Guardião derrotado| Card[Card de habilidade raro + cura]
    Card --> Deeper[Próxima fase, mais fundo]
    Deeper --> Combat
    Boss -->|Morreu| Death([Fim da run])
    Death --> Keep[Mantém o permanente: nunca volta vazio]
    Keep --> Meta[Baía de fabricação]
    Meta --> Trees[Árvores: moedas de inimigo = POTÊNCIA]
    Meta --> Shop[Arsenal: sucata = OPÇÕES]
    Trees --> Start
    Shop --> Start
```

## 16. Tema — Complexo industrial corrompido 🔒

Você é uma unidade de contenção (plataforma Sentinel) descendo por uma megaestrutura industrial que falhou. Máquinas enlouquecidas **e** corrupção orgânica que fica mais densa quanto mais fundo. Máquina+orgânico justifica as duas famílias de inimigo; descer = corrupção mais densa = mais difícil; a arma puxa energia que superaquece (o calor é diegético). Placeholder de arte: formas geométricas estilizadas.

## 17. Roadmap e em aberto

**Vertical slice 🔒** já está implementado e jogável: combate central (mover/atirar/melee/esquiva/calor), 4 armas, granada, 3 árvores com gateways e keystones, guardiões, cards de boss, melhorias de nível, e o loop morte→upgrade→roda de novo.

**Próximos passos sugeridos:** playtest de balanceamento contínuo; mais arquétipos/guardiões; sistema de itens equipáveis (3 slots — vida/dano/recursos — projetado para suportar efeitos condicionais depois); mais áreas/árvores.

**Em aberto ❓:** números finais (só com playtest); efeitos condicionais de itens; quantidade final de áreas/árvores; chefe de fim de área dedicado ou só profundidade-alvo.

## Histórico de versões (resumo)

- **v0.21** — franco-atirador mira o jogador e trava só no fim (bala mais rápida, sempre em par); guardião com 6 de escolta; tiro guiado volta a seguir o cursor e dobra o alcance; forja ambulante esquenta bem mais.
- **v0.20** — Baia de acoplagem custa 120 núcleos; enxame mais rápido que o jogador e com mais vida; fantasma teleporta ~1s; ataques melee inimigos 2× mais rápidos; cura do Sustentador dobrada (12%/s); chance de corrompido 3% na fase 1 +3%/fase (teto 60%).
- **v0.19** — moedas renomeadas (c1 → sucata, custo +25%; scrap → metal); guardiões mais duros com escolta e reposição durante a luta; enxame (variedade de melee); sistema de inimigos corrompidos (9 arquétipos, chance de spawn 2/6/8/10%).
- **v0.18** — Câmara Ampla eleva o limiar de superaquecimento (marca amarela anda pra frente); Forja Ambulante (fase 6, aura de calor) e Tecelã Corrompida (fase 7, cura aliados) adicionadas.
- **v0.17** — Tesla e Passo de fase viram descarga única de 20% da vida máx.; Nanorreparo 0,5/0,8/1,2%; custos de árvore c2 ×1,4 e c3 ×1,6; inimigos +15%/fase de dano a partir da fase 5; tiro guiado + projétil duplo miram alvos distintos.
- **v0.16** — voz de lançamento removida (variava entre navegadores); melhorias de nível sempre em 5 cards.
- **v0.15** — identidade Sentinel; telas de terminal no boot/morte; bala do jogador azul.
- **v0.14** — cards de melhoria de nível (20 melhorias, até 3 tiers); reestilização das telas de card.
- **v0.13** — nó Estilhaço (fragmentos radiais em área).
- **v0.11–0.12** — habilidades de boss (13 cards, efeitos de bala); rebalanceamento por profundidade.
- **v0.9–0.10** — Árvore 3, drone, hold-to-unlock; UX do Arsenal e das árvores; separação de hitbox.
- **v0.7–0.8** — 4 guardiões rotativos; sustains de sobrevivência.
- **v0.4–0.6** — composição em pools, guardião de fase, novos inimigos, barra de progresso, HUD de recargas.
- **v0.2–0.3** — configurações/volume, êmbolo resfria ao acertar, aba de atributos, combate mais letal.
