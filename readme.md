
# Documento de Design — Núcleo Profundo · Protocolo de Contenção

> **Versão 0.28 — documento vivo.** O documento reflete o **protótipo efetivamente implementado** em `index.html`, não apenas a intenção de design. Decisões travadas: 🔒. Ainda em aberto: ❓.
>
> **A mudança estrutural mais importante desde a v0.16 (v0.24):** as armas **deixaram de ser compras permanentes**. Agora você começa toda descida só com a Pistola e adquire as demais **por sorteio, dentro da run**, na Sala de Fabricação. O Arsenal da meta virou uma loja de **melhorias permanentes**, não de armas.

## 1. Conceito em uma frase

Um **run-based incremental de ação 2D top-down**: você faz uma run ativa de combate, morre, gasta o que ganhou em upgrades permanentes, e volta mais forte — descendo cada vez mais fundo por uma colônia de mineração tomada por um fungo alienígena, desbloqueando moedas, árvores de habilidade e regiões novas ao longo do caminho — até chegar ao Núcleo Fúngico que causou tudo (§16).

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
- **Identidade Sentinel:** o jogador é a plataforma SNT-NN (número da run) — a máquina imune à infecção construída pela corporação (§16). Telas de terminal digitadas no boot e na morte. *(A locução por síntese de fala foi removida na v0.16.)*
- **Sprites (v0.27–0.28):** o jogador usa spritesheet de caminhada (`assets/player/`) e as armas têm spritesheets próprias (`assets/weapons/`) com pivô, boca de cano e rotação calibráveis por arma (`WSPRITES`). Armas sem sprite ainda caem no da pistola. O disparo nasce **na boca do cano do sprite**, não no centro do jogador.
- **Sala do desenvolvedor (v0.25):** acessível pelas Configurações. Sem dano, todas as armas, spawn manual de qualquer inimigo, nível de arma +1, marcadores de pivô/cano para calibrar sprites. **Não afeta o save** nem conta como descida.
- **Relatório de descida (v0.22):** ao morrer, a tela meta mostra duração, dano causado, dano recebido, vida curada, abates, nível alcançado e todos os protocolos (habilidades + melhorias) integrados na run.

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
| **Q** | Granada (se adquirida) · descarta a arma sorteada quando os slots estão cheios |
| **1–4** | Trocar entre as armas coletadas **nesta run** |
| **E** | Sortear arma na caixa da Sala de Fabricação |
| **P** | Pausa · **M** som |

Uma **barra de armas** no canto inferior esquerdo mostra os slots ocupados e o nível de cada arma.

**Arena fechada 🔒:** spawns vêm dos quatro lados; o jogador pode ser encurralado de propósito.

**Anti-kiting 🔒:** três defesas juntas — (1) arena fechada, (2) inimigos à distância sempre presentes na composição + inimigos que aceleram +3%/fase, (3) o sistema de calor.

## 5. Sistema de calor (o "Icor")

O gancho de skill principal. A arma esquenta ao atirar e esfria quando parada.

**Regra que impede a frustração 🔒:** superaquecer **nunca** remove o controle — só encarece a escolha. Implementação atual (`heatFactor`): abaixo do **limiar** de calor a arma é plena; do limiar até o teto (100) a eficiência cai progressivamente (cadência e dano), mas **nunca chega a zero**. Atirar no vermelho é ineficiente, não impossível.

**Limiar vs. teto (v0.18):** a marca amarela da HUD é o limiar (padrão **60%**). A melhoria **Câmara Ampla** agora **empurra o limiar pra frente** (+12/+24/+30%), em vez de aumentar o teto — a zona segura cresce visivelmente e a marca anda pra direita. A penalidade de superaquecimento ainda pode ser suavizada pela melhoria Tolerância Térmica.

**Válvula de resfriamento: o melee 🔒** — o golpe de êmbolo **resfria a arma ao acertar** um inimigo (não ao errar). Cria a decisão constante: *recuo atirando e deixo esquentar, ou entro na faca pra resetar o calor?*

**Outros resfriamentos:** abate com o nó "Ciclo térmico" resfria; a melhoria de nível "Refrigeração por impacto" tier 3 zera metade do calor atual; recâmara dupla dá chance de disparo sem custo de calor.

## 6. Arsenal — armas (o eixo horizontal, reformulado na v0.24)

**Armas agora são conteúdo de run, não de meta 🔒.** Toda descida começa só com a **PISTOLA DE ARCO**. As outras 12 caem por **sorteio na Sala de Fabricação** e valem só naquela descida.

**A Sala de Fabricação:** a cada **2 fases** (profundidades pares), depois do guardião, o jogador entra numa sala segura com uma **caixa** e uma **porta**. Gastar **metal** na caixa (tecla **E**) sorteia uma arma. O **preço dobra a cada compra** dentro da mesma sala (começa em 40) — a decisão é *puxo mais uma ou guardo o metal?*. Dá pra atirar na sala para testar a arma que caiu. Sair pela porta avança a fase.

**Regras do sorteio:**

- **Duplicata sobe o nível** da arma: +12% de dano, +5% de cadência e −4% de calor por nível.
- Cabem **4 armas** por run; com os slots cheios, a arma sorteada fica pendente e o jogador **troca (2/3/4)** ou **descarta (Q)**.
- Raridade define o peso no sorteio: comum → incomum → rara → épica → lendária.

| Arma | Mecânica | Identidade | Raridade |
|---|---|---|---|
| **PISTOLA DE ARCO** | padrão | Coringa equilibrado — sempre no slot 1 | inicial |
| **REPETIDOR DE FLECHETAS** | padrão | Rajada de 3 dardos, calor baixo | comum |
| **DIFUSOR DE ONDAS** | onda | Onda de choque que atravessa e **empurra**; alcance escala com os upgrades de êmbolo | comum |
| **FRAGMENTADORA** | padrão | 8 balins, cone largo, queda de dano à distância | incomum |
| **LANÇADOR DE PLASMA** | plasma | Projétil lento que **explode em área** no impacto | incomum |
| **DIVISOR DE FENDA** | split | A carga se **parte em 3** após percorrer uma distância | incomum |
| **AGULHADOR** | padrão | Dano contínuo altíssimo — hard mode de calor | rara |
| **EMISSOR DE FÓTONS** | railbeam | Descarga **laser instantânea** que perfura tudo alinhado | rara |
| **CANHÃO GAUSS** | carga | **Segure para carregar**; dano escala com a carga, perfurante | rara |
| **FEIXE DE ÍONS** | feixe | Laser **contínuo** que derrete — cozinha a arma rápido | épica |
| **FLAK ESTILHAÇANTE** | flak | **Detona à distância** num leque de 8 fragmentos | épica |
| **REATOR INSTÁVEL** | heatscale | Dano **aumenta com o calor** (até ~3,6× a 100%) — premia andar na linha vermelha | épica |
| **LANÇADOR DE SINGULARIDADE** | singularidade | Orbe que **puxa** os inimigos para um ponto por alguns segundos | lendária |

O REATOR INSTÁVEL é a arma-tese do sistema de calor: inverte a regra e transforma o superaquecimento em recurso.

**Arsenal na meta (v0.24):** virou loja de **melhorias permanentes** compradas com metal, que valem sempre que a arma cair na sua mão. Na prática restam a **pistola** (dano/cadência), o **drone** e a **granada** — os upgrades específicos das armas sorteadas foram removidos, já que elas não são mais posse permanente.

**Granada (slot separado, tecla Q) 🔒:** consumível com cargas e recarga, comprada por 220 de metal. Explosão em área. Upgrades: Bandoleira (+1 carga), Carga reforçada (+35% dano/nível), recarga.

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

Qualquer inimigo normal pode nascer **corrompido** durante o jogo (não é exclusivo de boss). Têm aparência distinta (halo pulsante roxo/verde + núcleo), **+50% de vida**, dropam mais, e ganham um comportamento novo. Chance de spawn: **zero na fase 1** (v0.26), depois **3% × profundidade**, com teto de 60% para sempre sobrar inimigo normal (ex.: fase 5 = 15%, fase 10 = 30%).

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

Cada fase termina num guardião. **8 tipos (v0.23)**, sorteados por peso e com profundidade mínima — os mais difíceis são raros e só aparecem fundo. O sorteio evita repetir o boss da fase anterior.

| Guardião | Gimmick | Entra | Peso |
|---|---|---|---|
| **GUARDIÃO** | Investida telegrafada + rajada radial | 1 | 3,0 |
| **ENXAMEADOR** | Invoca lacaios + zonas telegrafadas | 1 | 2,6 (×0,3 nas fases 1–2) |
| **CUSTÓDIO BLINDADO** | Escudo cinético imune a projéteis — **só o êmbolo rompe** | 2 | 2,2 |
| **ARTILHEIRO ORBITAL** | Padrão de tiro orbital | 3 | 2,0 |
| **URDIDOR DE ESPIRAIS** | Tece 2 braços de espiral giratória + leque mirado | 3 | 1,8 |
| **NÚCLEO PULSANTE** | Anéis de balas com **uma brecha aleatória** + detonações ao redor | 4 | 1,5 |
| **ESPECTRO DE FASE** | Teleporta ao redor do jogador; ao surgir solta estrela de balas + laser | 5 | 1,1 |
| **SEGADOR ÓPTICO** | **Varre a arena com laser giratório** — obriga a esquivar (i-frames atravessam) | 5 | 0,9 |

**Vida (v0.23):** `780·(1 + 0,8·(d−1)) + 55·(d−1)²` — o termo quadrático faz o boss pesar cada vez mais nas profundidades. O escudo do Custódio **não soma vida**: 40% do total vira escudo quebrável e 60% vira vida, então ele não fica mais tanque que os outros.

Ao ser neutralizado: cura total do jogador, drop de moedas por tier, e **oferta de card de habilidade** (ver §11). Em profundidade **par**, o guardião é seguido pela **Sala de Fabricação**.

**Escolta do guardião (v0.19, reforçada na v0.21):** o boss não vem sozinho. Entram **6 inimigos leves** junto e, durante a luta, a arena é **reabastecida** periodicamente. O objetivo é impedir que o jogador ignore a arena e foque só o boss.

## 9. Economia — moedas

Cada moeda é uma **intenção** 🔒 (nomes revisados na v0.19):

| Recurso | Origem | Propósito |
|---|---|---|
| **Metal** (scrap) | Mapa + drop ocasional (~32% dos abates) | **Opções** (horizontal): sorteio de armas na Sala de Fabricação (v0.24), granada e melhorias permanentes do Arsenal |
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

Descida contínua 🔒. `phaseQuota = 12 + 7·d` inimigos por fase; HP dos inimigos `×(1 + 0,4·(d−1))`; velocidade +3%/fase. **A partir da fase 5, o dano dos inimigos escala +15%/fase além da 4** (`enemyDmgMul`).

**Escala do jogador (v0.25):** o dano base subiu de 120 para 150 (+25%) e passou a escalar **+25% por fase** de profundidade (era +10%). A intenção é que a run *acelere* enquanto desce, em vez de virar uma esponja de bala.

**Ajuda de início (v0.26) 🔒:** as fases 1–3 têm inimigos **enfraquecidos** — dano ×0,60/0,72/0,85 e vida ×0,80/0,90 — e a ajuda **some por completo na fase 4**. Ela não dá nenhum bônus ao jogador; só alivia quem ainda é fraco nas primeiras runs. Quem já é forte varre essas fases de qualquer jeito. Na mesma linha, **não nascem inimigos corrompidos na fase 1**.

| Fase | Composição (pesos) | Marco |
|---|---|---|
| 1 | Corredor + Enxame + Atirador | Ajuda de início ativa; sem corrompidos |
| 2 | + Brutamontes/Artilheiro | Componentes (c2) aparecem · **1ª Sala de Fabricação** |
| 3 | Brutamontes/Artilheiro/Bombardeiro | Árvore 2 viável |
| 4 | + Elite + Lançadora | Núcleos (c3) aparecem · fim da ajuda de início · Sala de Fabricação |
| 5 | Elite domina, dano dos inimigos escalando | Árvore 3 |
| 6 | + Forja Ambulante (aura de calor) | Aperta a gestão de calor · Sala de Fabricação |
| 7+ | + Tecelã Corrompida (cura aliados) | Prioridade de alvo vira decisão |

*A Sala de Fabricação abre depois do guardião de toda profundidade **par**.*

## 14. Persiste vs. reseta

| Persiste | Reseta a cada run |
|---|---|
| Nós de árvore, granada, melhorias permanentes do Arsenal, moedas/metal acumulados, árvores desbloqueadas, recordes | Posição/HP, calor, profundidade, inimigos, **habilidades de boss**, **melhorias de nível**, **as armas sorteadas e seus níveis** (v0.24) |

A run inteira é descartável — inclusive o loadout de armas. O que fica é o **poder de base** (árvores) e as **melhorias que se aplicam a qualquer arma que caia na sua mão**.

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
    Card --> Even{Profundidade par?}
    Even -->|Sim| Room[Sala de Fabricação: metal sorteia arma, preço dobra]
    Room --> Deeper[Próxima fase, mais fundo]
    Even -->|Não| Deeper
    Deeper --> Combat
    Boss -->|Morreu| Death([Fim da run])
    Death --> Report[Relatório da descida]
    Report --> Keep[Mantém o permanente: nunca volta vazio]
    Keep --> Meta[Baía de fabricação]
    Meta --> Trees[Árvores: moedas de inimigo = POTÊNCIA]
    Meta --> Shop[Arsenal: metal = melhorias permanentes]
    Trees --> Start
    Shop --> Start
```

## 16. Lore — a colônia de mineração e o Núcleo Fúngico 🔒

**A premissa:** uma corporação de mineração ❓*(nome ainda não decidido)* localizou um planeta com um **mineral raro** e enviou equipes **totalmente robóticas** para erguer uma base de extração — sem tripulação humana. A operação correu bem por meses, escavando cada vez mais fundo.

**O que estava lá embaixo:** enterrado nas camadas profundas do planeta havia um **núcleo de fungo alienígena**. A escavação o rompeu, e o fungo — livre pela primeira vez — **infectou os robôs de mineração**. É por isso que a base falhou e é por isso que você desce.

**Por que o jogador existe:** a empresa respondeu construindo uma máquina que o fungo **não consegue infectar** — a plataforma **Sentinela**, o jogador. A missão não é resgatar a base: é **descer até o Núcleo Fúngico e eliminá-lo**. Isso torna o núcleo o **chefe final do jogo** e resolve o ❓ antigo de "chefe de área dedicado ou só profundidade-alvo": **o fundo tem um fim, e ele tem cara.**

### A infecção como escala de dificuldade visual 🔒

A profundidade não muda só os números — muda **quanto do inimigo ainda é robô**. É a régua visual da dificuldade:

| Grau de infecção | Aparência | Quem |
|---|---|---|
| **Infectado leve** | Robô de mineração praticamente normal, só com um **pequeno cogumelo alienígena grudado** no chassi | Inimigos padrão das primeiras fases (corredor, atirador, enxame) |
| **Infectado avançado** | Metade do corpo tomada pelo fungo; a máquina ainda aparece por baixo | Inimigos pesados e de elite das fases fundas (brutamontes, artilheiro, aberração de elite, **Forja Ambulante**) |
| **Criatura fúngica pura** | **Não é robô** — é o fungo em forma própria, um minion gerado pelo Núcleo | Bombardeiro/explosivos, Tecelã Corrompida |

Essa divisão dá lastro narrativo a mecânicas que já existem: a **Tecelã** cura por filamento porque é tecido fúngico, não engenharia; os **explosivos** se rompem espalhando esporos; e os **inimigos corrompidos** (§7) são a infecção transbordando para além do padrão.

**Forja Ambulante:** não é criatura do fungo — é uma **máquina de refino do mineral**, parte da operação original da base, agora infectada e vagando. A **aura de calor** que ataca sua gestão térmica é o processo de refino ainda rodando sem controle. Isso explica por que ela é lenta, blindada e quente, sem precisar de justificativa fúngica.

*(Descrições individuais de cada inimigo ficam para depois — por enquanto só a Forja está detalhada.)*

**Consequências de design que isso trava:**

- Descer = **menos máquina, mais fungo**. A paleta e a silhueta devem escorregar de metal industrial para orgânico conforme a profundidade.
- O Sentinela é **imune à infecção, não ao dano** — ele apanha, mas nunca vira inimigo. Isso preserva a fantasia de "a única coisa limpa aqui embaixo".
- O **calor continua diegético**: a arma puxa energia do próprio reator da plataforma e superaquece.
- Placeholder de arte atual: sprites do Sentinela e da pistola prontos; o resto ainda em formas geométricas estilizadas.

**Em aberto ❓:** nome da corporação; se o mineral raro tem função mecânica (o **metal** já é a moeda de opções — pode ser ele); se o Núcleo Fúngico é uma luta única ou uma sequência de fases.

## 17. Roadmap e em aberto

**Vertical slice 🔒** implementado e jogável: combate central (mover/atirar/melee/esquiva/calor), **13 armas com mecânicas distintas** + Sala de Fabricação, granada, 3 árvores com gateways e keystones, **8 guardiões**, 10 arquétipos de inimigo + 9 corrupções, cards de boss, melhorias de nível, relatório de descida, sala do desenvolvedor, e o loop morte→upgrade→roda de novo.

**Próximos passos sugeridos:** sprites para as armas restantes (hoje só pistola e gauss têm; as demais usam o da pistola); playtest de balanceamento do sorteio (pesos de raridade e curva de preço da caixa); sistema de itens equipáveis (3 slots — vida/dano/recursos — projetado para suportar efeitos condicionais depois); mais áreas/árvores.

**Em aberto ❓:** números finais (só com playtest); se o preço dobrando na Sala de Fabricação é agressivo demais; se 4 slots de arma é o número certo; efeitos condicionais de itens; quantidade final de áreas/árvores. *(O "chefe de fim de jogo" deixou de ser dúvida: é o **Núcleo Fúngico** — ver §16.)*

## Histórico de versões (resumo)

- **v0.28** — o disparo nasce na boca do cano do sprite da arma (offset correto).
- **v0.27** — sprites: spritesheet de caminhada do Sentinela e sprite da pistola; sistema `WSPRITES` com pivô/cano/rotação calibráveis por arma.
- **v0.26** — ajuda de início (inimigos das fases 1–3 enfraquecidos, some na 4); sem corrompidos na fase 1; alcance do Difusor de Ondas escala com o êmbolo e o projétil duplo dobra o dano da onda; upgrades de cadência aceleram o carregamento do Gauss; drops do boss recolhidos antes de entrar na sala; fantasma translúcido; tiro do jogador redondo.
- **v0.25** — **Sala do Desenvolvedor** (sem dano, todas as armas, spawn manual, marcadores de pivô); dano do jogador +25% de base e escalando +25%/fase (era +10%); Urdidor com menos balas; brecha do Núcleo Pulsante em direção aleatória; zumbido de feixe contínuo.
- **v0.24** — **reforma das armas:** 13 armas com mecânicas próprias (plasma, divisor, flak, feixe, carga, heatscale, onda, railbeam, singularidade); armas viram loot de run sorteado na **Sala de Fabricação** a cada 2 fases (preço dobra); duplicata sobe o nível; 4 slots com troca 1–4; barra de armas na HUD; Arsenal da meta vira loja de melhorias permanentes.
- **v0.23** — 8 guardiões sorteados por peso e profundidade mínima (Urdidor de Espirais, Núcleo Pulsante, Espectro de Fase, Segador Óptico); vida de boss muito maior com termo quadrático; lasers de boss com telegrafe e varredura.
- **v0.22** — relatório detalhado da descida (duração, dano causado/recebido, cura, abates, nível, protocolos integrados); menu de contexto do navegador desativado.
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
