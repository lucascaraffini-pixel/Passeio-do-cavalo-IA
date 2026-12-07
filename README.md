# Passeio-do-cavalo-IA
Laboratório interativo em HTML/JS de Neuroevolução (Rede Neural + Algoritmo Genético) para descobrir milhares de ciclos fechados exclusivos no Passeio do Cavalo 8×8, com diagnóstico neural em tempo real.

https://lucascaraffini-pixel.github.io/Passeio-do-cavalo-IA/

# Passeio do Cavalo — Laboratório de Neuroevolução (v1.0)

**Acesse online:** [https://lucascaraffini-pixel.github.io/Passeio-do-cavalo-IA/](https://lucascaraffini-pixel.github.io/Passeio-do-cavalo-IA/)

O **Passeio do Cavalo — Laboratório de Neuroevolução** é uma aplicação web interativa construída em arquivo único (HTML5, CSS3 e JavaScript puro com renderização em Canvas 2D HiDPI), que roda integralmente no navegador sem dependências externas. O software desafia uma população de redes neurais a aprender, do zero e sem nenhuma heurística pré-programada, a resolver o clássico problema do Passeio do Cavalo em um tabuleiro 8×8 — visitando todas as 64 casas sem repetir nenhuma posição.

---

## Como a IA funciona (Motor de Neuroevolução)

Em vez de memorizar sequências fixas de movimentos, cada cavalo possui uma rede neural avaliadora de jogadas (*Move Scorer*) que analisa todas as casas legais disponíveis a cada passo e salta para aquela que receber a maior nota. Na v1.0, o motor evolutivo opera com a seguinte arquitetura:

* **População fixa de 100 cavalos por geração:** a Geração 1 nasce com pesos 100% aleatórios (inicialização Xavier suave), evoluindo exclusivamente por seleção natural e ajuste de pesos.

* **Rede neural configurável (`7 → 8 → 1` por padrão, 73 genes):** usa ativação `tanh` na camada oculta e saída linear para pontuar cada jogada candidata.
* **7 variáveis de entrada normalizadas (`[0, 1]`):** a rede enxerga apenas leituras geométricas e topológicas de cada casa candidata — saídas livres (`x1`), menor grau dos vizinhos (`x2`), média de saídas dos vizinhos (`x3`), distância ao centro (`x4`), distância à borda (`x5`), densidade da vizinhança 3×3 (`x6`) e progresso da partida (`x7`).
* **Algoritmo Genético com anti-vício:** combina elitismo dos 8 melhores indivíduos, seleção por torneio (4 candidatos), cruzamento misto (uniforme + interpolação linear) e mutação gaussiana (taxa base de 12%). O treino multi-origem (ativado por padrão) avalia cada rede na casa inicial escolhida (60% do fitness) e em 2 casas aleatórias extras por geração (20% cada), incentivando generalização em vez de decorar o início.
* **Onda anti-estagnação automática:** após 15 gerações consecutivas sem quebra de recorde global, o sistema dobra a taxa de mutação (até 32%) e substitui os 30 piores cavalos por redes totalmente novas para escapar de mínimos locais.
* **Regra de Vitória Imediata:** assim que o primeiro cavalo atinge 64/64 casas a partir da origem definida, o treinamento é encerrado e o campeão é salvo com banner persistente e relatório completo (geração, ID do cavalo, tempo decorrido e sequência algébrica dos 64 saltos pronta para cópia).
---
## Recursos Interativos e Ferramentas de Análise

Além de executar o treinamento, a primeira versão foi desenhada como um laboratório visual para inspecionar o raciocínio e o dimensionamento da rede em tempo real:

* **Tabuleiro 8×8 interativo:** permite clicar em qualquer casa (com o treino pausado) para definir o ponto de partida, exibe o rastro numerado em gradiente e mostra diretamente no tabuleiro as notas atribuídas pela IA às jogadas candidatas.
* **Controle de ritmo e inspeção passo a passo:** inclui modos de velocidade **Lento** (animação salto a salto), **Rápido** e **Turbo**, avanço manual de `+1 Geração` e uma linha do tempo com *slider* e botões de reprodução. Ao clicar em qualquer jogada candidata descartada, o usuário visualiza como a rede reagiu àquela alternativa.
* **Janela Visual e Diagnóstica da Rede Neural:** desenha ativações e pesos sinápticos (positivos em esmeralda, negativos em rosa), calcula a importância percentual de cada uma das 7 entradas e classifica cada neurônio oculto em **ATIVO**, **SAT** (saturado) ou **OFF** (contribuição inferior a 2%), gerando alertas automáticos sobre sobredimensionamento ou gargalo de capacidade — com opção de modal expandido e tabela estatística detalhada por neurônio.
* **Relatório Global de Evolução:** apresenta indicador automático de tendência (*Evoluindo Rápido*, *Evoluindo*, *Estabilizando*, *Começando a Estagnar*, *Onda de Mutação Ativa* ou *Campeão*), 6 cartões de KPIs, gráfico interativo com *tooltip* (Recorde, Melhor, Média dos 100 cavalos, Pior e marcadores de ondas de mutação) e tabela de histórico por geração.
* **Laboratório de Arquitetura retrátil:** permite alternar entre 1 ou 2 camadas ocultas (2–16 neurônios na 1ª e 2–12 na 2ª), ligar ou desligar individualmente as 7 entradas, alternar o treino multi-origem e visualizar a contagem de genes em tempo real antes de reiniciar o experimento.
---
## Opções curtas (para o campo *About* do GitHub ou divulgação)

* **Curta (GitHub About):**
> Laboratório interativo de Neuroevolução no navegador que treina 100 redes neurais por geração para resolver o Passeio do Cavalo (8×8) do zero, com diagnóstico de neurônios, inspeção passo a passo e gráficos em tempo real.
> 
* **Média (Post / Portfólio):**
> Publiquei a v1.0 do **Passeio do Cavalo — Laboratório de Neuroevolução**, uma aplicação web 100% em HTML/CSS/JS puro onde redes neurais aprendem do zero, via Algoritmo Genético (100 cavalos/geração), a percorrer todas as 64 casas do tabuleiro sem repetir nenhuma. A ferramenta permite escolher a casa inicial, inspecionar a nota que a IA deu a cada salto, auditar neurônios ativos/saturados/ociosos e modificar a arquitetura da rede em tempo real. Teste direto no navegador: [https://lucascaraffini-pixel.github.io/Passeio-do-cavalo-IA/](https://lucascaraffini-pixel.github.io/Passeio-do-cavalo-IA/)

Se quiser, posso formatar esse conteúdo diretamente como um arquivo `README.md` pronto para colar no repositório (com badges, instruções de uso local e seção de tecnologia
