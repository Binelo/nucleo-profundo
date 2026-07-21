
# Documento de Design — Núcelo Profundo - protocolo de contenção (título provisório)

> Versão 0.1 — documento vivo. As decisões marcadas com 🔒 são consideradas travadas; as marcadas com ❓ ainda estão em aberto.

## 1. Conceito em uma frase

Um **run-based incremental de ação 2D**: você faz uma run de combate top-down, morre, gasta o que ganhou em upgrades permanentes, e volta mais forte — indo cada vez mais fundo por um complexo industrial corrompido, desbloqueando moedas, árvores de habilidade e regiões novas ao longo do caminho.

**Referências de família:** Increlution, NGU Idle, as zonas de aventura de idle RPGs — mas com uma run *ativa* (mouse + teclado, mira e esquiva), não automática.

## 2. Os dois loops (a máquina)

O jogo inteiro é dois loops encaixados. **A run é o teste; a meta é o jogo.**

**Loop interno — a run:** Você entra na profundidade atual com a build permanente que já tem. Enfrenta ondas cada vez mais duras, coletando moedas e sucata. A run continua até você **morrer**. Quanto melhor a build, mais fundo você chega.

**Loop externo — a meta:** Ao morrer, você **mantém tudo que coletou**. Gasta em árvores (potência) e na loja de armas (opções). A próxima run começa mais forte. De vez em quando compra um **upgrade-marco** que adiciona mecânica nova.

**A regra de ouro 🔒:** Toda run, mesmo falhada, deixa algo permanente. Nunca se volta de mãos vazias. É isso que faz repetir ser progresso, não punição.

**A "virada":** As primeiras runs batem num muro rápido. Cada upgrade estica o muro. Atingir uma profundidade nova pela primeira vez a desbloqueia permanentemente (nova moeda + nova árvore), a dificuldade reseta pra cima, e o ciclo recomeça num tier mais alto. Esse "encolher e reesticar" é o vício central.

## 3. Gameplay da run (momento a momento)

**Alvo de sensação 🔒:** desafiador mas justo. Os stats carregam ~70% da sobrevivência; a skill do jogador é o multiplicador de ~30% em cima. Chegar mais fundo sempre parece progressão (a build melhorou), mas um jogador habilidoso ainda espreme mais da mesma build.

**Controles:** WASD (movimento), Mouse (mira), Botão esquerdo (atirar), Botão direito (melee em raio à frente), Espaço/Shift (esquiva com i-frames), tecla dedicada (granada).

**Arena fechada 🔒:** o jogador pode ser encurralado, de propósito. Spawns vêm de mais de um lado.

**Anti-kiting (o problema central do gênero) 🔒** — três defesas juntas pra impedir que o jogo vire "recuar e atirar encarando a tela": (1) arena fechada, (2) variedade de velocidade/ângulo — alguns inimigos mais rápidos que o recuo, forçando esquiva, (3) o sistema de calor.

## 4. Sistema de calor (o "Icor")

O gancho de skill principal. A arma esquenta ao atirar e esfria quando parada.

**Regra que impede a frustração 🔒:** superaquecer NUNCA remove o controle — só encarece uma escolha. Nada de trava dura que deixa você desarmado e parado. Em vez disso, **soft cap com penalidade progressiva**: conforme esquenta, a arma piora aos poucos (cadência e/ou dano caem), mas **nunca chega a zero**. Você sempre pode atirar; atirar no vermelho é só ineficiente. O experiente pulsa rajadas; o novato segura o gatilho e atira pior. Ninguém fica indefeso. A diferença entre "não posso atirar" e "meu tiro tá fraco, melhor pulsar" é enorme — só a segunda é aceitável.

**Válvula de resfriamento: o melee 🔒** — o golpe corpo a corpo resfria a arma (ou ao menos não a esquenta) e faz mais dano num raio à frente, mas te obriga ao perigo. Cria a decisão constante: *recuo atirando e deixo esquentar, ou entro na faca pra limpar e resetar o calor?* Sempre há uma saída ativa; nunca encurralado sem opção.

**Calibragem inicial 🔒:** teto de calor generoso no começo. A gestão só aperta nas fases fundas e com armas que esquentam rápido. O início é solto; o calor cresce como camada junto com a maestria.

## 5. Loja de armas (o eixo horizontal)

Comprada com **sucata**. Adiciona o eixo *horizontal*: escolhas que não são melhores, são **diferentes**.

**Regra de balanceamento 🔒:** nenhuma arma é a melhor em tudo. Cada uma domina um cenário e sofre em outro.

| Arma | Domina | Sofre | Calor |
|---|---|---|---|
| **Pistola** (padrão) | Coringa equilibrado | Sem picos | Neutra |
| **Escopeta** | Dano alto de perto, cone largo (mata enxame grudado) | Quase inútil de longe | Neutra |
| **Sniper** | Atravessa inimigos alinhados | Fraca contra enxame espalhado | Neutra |
| **Metralhadora** | Dano contínuo altíssimo | Esquenta rápido | **Esquenta muito** — "hard mode de calor" voluntário |

**Granada (slot separado) 🔒:** não é arma — é consumível/cooldown em botão próprio. Resposta em área para quando o enxame te cerca e você não quer arriscar o melee.

## 6. Inimigos (arquétipos e papéis)

Cada arquétipo ensina uma resposta diferente.

| Arquétipo | Comportamento | Ensina | Entra em |
|---|---|---|---|
| **Corredor** | Melee, corre e ataca após delay telegrafado | Espaçamento; o perigo é o volume | Fase 1 |
| **Atirador** | Ataca à distância | Punir ficar parado, priorizar alvo | Fase 1–2 |
| **Enxame** | Muitos fracos e rápidos | Área e reposicionamento | Fase 2+ |
| **Área/explosivo** | Deixa perigo no chão ou explode ao morrer | Disciplina de movimento | Fase 3+ |
| **Brutamontes** | Muito HP e dano | Prioridade de alvo | Fases fundas |

Começar só com **corredor + atirador** no protótipo.

**Amarra chave 🔒:** o inimigo que dropa a moeda-2 é o que exige a build que a moeda-2 compra. Caçar a moeda e ficar mais durão viram a mesma ação. O jogo se auto-ensina.

## 7. Progressão de fases

A run é uma **descida contínua 🔒**: você empurra por fases cada vez mais duras na mesma run até morrer. "Chegar na área X" pela primeira vez desbloqueia permanentemente a moeda e a árvore.

| Fase | Composição | Desbloqueio |
|---|---|---|
| 1 | 100% padrão | — |
| 2 | ~70–80% padrão + ~20–30% fortes (dropam moeda-2) | Moeda-2 aparece |
| 3 | 100% fortes | **Árvore 2** |
| 4 | ~70–80% fortes + ~20–30% mais fortes | Moeda-3 aparece |
| 5+ | padrão se repete subindo de tier | Árvore 3, moeda-4... |

**Por que não precisa de conversão de moedas 🔒:** dentro da Árvore 1 há um ou outro upgrade que custa moeda-2, e desbloquear o galho do keystone da Árvore 1 exige só **1 moeda-2**. Logo, o jogador não precisa terminar a fase 2 na primeira vez — só **matar um inimigo forte** — pra destravar um upgrade significativo. Depois farma mais pra terminar a fase 2 com facilidade. A Árvore 2 só abre na fase 3. Bootstrap resolvido sem galinha-e-ovo e sem conversão.

## 8. Economia — moedas

Cada moeda é uma **intenção**, dois propósitos que não se confundem 🔒:

| Recurso | Origem | Propósito |
|---|---|---|
| **Sucata** | Mapa + drop ocasional | **Opções** (horizontal): armas e granadas |
| **Moeda-1** | Inimigos padrão | **Potência**: Árvore 1 |
| **Moeda-2** | Inimigos fortes (fase 2+) | Árvore 2 + nós avançados da Árvore 1 |
| **Moeda-3+** | Mais fortes (fase 4+) | Árvores seguintes |

Sucata = horizontalidade (o que você *pode* fazer). Moedas de inimigo = verticalidade (quão *forte* você é).

## 9. Árvores de habilidade

Cada área nova traz uma árvore. Alvo: **10 a 15 habilidades por árvore 🔒**.

**Identidade por árvore 🔒:** nós genéricos podem se repetir (ralo pra gastar moeda, custando mais nas árvores avançadas), mas cada árvore tem **keystones únicos que nunca se repetem**. É o keystone único que faz desbloquear uma árvore empolgar. Especialização sugerida: Árvore 1 Ofensiva, Árvore 2 Sobrevivência/Sustain, Árvore 3 Economia/Crítico, Árvore 4 Utilidade.

**Galhos por árvore:** dano (ex. "+10%" ×5, nó de ralo), crítico (chance/dano), defesa (vida/resistência), recursos (mais coleta).

**O keystone (1+ por árvore) 🔒:** pelo menos uma habilidade de alto impacto, mais cara para o momento em que é liberada, exigindo juntar moedas. Quando adquirida, muda como se joga — ex. atirar 2 balas em vez de 1, melee com segundo efeito, esquiva com carga dupla.

**Sempre relevantes 🔒:** quando a árvore 4 abre, o jogador já comprou tudo da árvore 1 — sem power creep que a torne lixo. As novas são camadas aditivas.

## 10. Drops e inventário

Inimigos têm **chance baixa** de dropar itens equipáveis. **Inventário — 3 slots 🔒:** vida/defesa, dano, recursos. Para a v1, itens "+X" simples estão ok, mas projetar os slots pra suportarem **efeitos condicionais** depois (ex. "item de dano: +30% mas só acima de 50% de vida") sem refazer o sistema. Não fechar essa porta.

## 11. Matemática do balanceamento

**Aditivo vs. multiplicativo 🔒:** aditivo dentro da mesma categoria, multiplicativo entre categorias. Todos os "+% dano" somam num balde (+10% ×5 = +50%); crítico é multiplicador separado; a bala extra é praticamente um multiplicador; itens são outra categoria multiplicativa. Crescimento exponencial gostoso sem os números virarem sopa de letrinha na fase 3.

## 12. Persiste vs. reseta

| Persiste | Reseta a cada run |
|---|---|
| Nós de árvore, armas/granadas, itens equipados, moedas/sucata acumuladas, áreas/árvores desbloqueadas | Posição/HP, calor da arma, profundidade da run, inimigos na arena |

## 13. Upgrades-marco (a espinha)

Os que **adicionam mecânica nova** e criam os momentos de "e se eu desbloquear *aquilo*...". Projetar 4–6 bem espaçados. Rascunho de ordem: (1) keystone da Árvore 1 (segunda bala), (2) primeira arma alternativa, (3) Árvore 2 na fase 3, (4) granada, (5) melee aprimorado, (6) Árvore 3 + arma de nicho.

## 14. Diagrama do fluxo (Mermaid)

```mermaid
flowchart TD
    Start([Início da run]) --> Combat[Combate na arena fechada]
    Combat --> Heat{Gerenciar calor}
    Heat -->|Atirar| Shoot[Dano à distância, arma esquenta]
    Heat -->|Melee| Melee[Dano em raio, resfria arma]
    Heat -->|Esquiva| Dodge[i-frames]
    Shoot --> Loot[Coleta moedas + sucata]
    Melee --> Loot
    Dodge --> Combat
    Loot --> Deeper{Sobreviveu à onda?}
    Deeper -->|Sim| Combat
    Deeper -->|Morreu| Death([Fim da run])
    Death --> Keep[Mantém tudo: nunca volta vazio]
    Keep --> Meta[Fase meta]
    Meta --> Trees[Árvores: moedas de inimigo = POTÊNCIA]
    Meta --> Shop[Loja: sucata = OPÇÕES]
    Meta --> Inv[Equipar itens, 3 slots]
    Trees --> Marco{Upgrade-marco?}
    Shop --> Start
    Inv --> Start
    Marco -->|Sim| NewMech[Nova mecânica: o jogo muda de cara]
    Marco -->|Não| Start
    NewMech --> Start
    Combat -.nova profundidade.-> Unlock[Desbloqueia área + moeda + árvore]
    Unlock -.-> Trees
```

## 15. Tema — Complexo industrial corrompido 🔒 (vetável)

Você é uma unidade de contenção descendo por uma megaestrutura industrial que falhou. Máquinas enlouquecidas **e** tomadas por corrupção orgânica que fica mais densa quanto mais fundo. Por que encaixa: máquina+orgânico justifica as duas famílias de inimigo (sentinelas atiradoras / enxames orgânicos); descer = corrupção mais densa = mais difícil; a arma puxa energia do núcleo que superaquece tudo (calor justificado pela ficção); moedas = tiers de recuperação. Alternativas: infestação pura, ou corrupção digital (aí o quadrado placeholder vira diegético). Placeholder de arte: quadrado estilizado, segue com ele no protótipo.

## 16. Roadmap

**⚠️ O maior risco é o escopo** — isto é dois jogos soldados (action em tempo real + incremental de economia profunda). **Vertical slice primeiro 🔒:** só a fase 1, combate central (mover/atirar/melee/esquiva/calor), uma moeda, uma árvore com ~5 nós + 1 keystone, e o loop morre→upgrade→roda de novo. Se isso já for divertido numa tarde de playtest, expanda. Se não for divertido com uma árvore, não vai ser com quatro. Depois: escopeta → atirador+moeda-2 → fases 2/3 e Árvore 2 → inventário/itens → granada/mais conteúdo.

## 17. Em aberto ❓

Engine (a definir — Godot/Unity mais diretos pra 2D top-down; Unreal alinha com o outro projeto mas é peso pra 2D); números concretos (só depois do slice, com playtest); efeitos condicionais de itens; quantidade final de áreas/árvores; chefe de fim de área ou só profundidade-alvo.
