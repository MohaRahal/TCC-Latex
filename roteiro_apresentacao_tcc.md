# Roteiro completo para apresentação do TCC

**Título:** Aprendizado de Máquina em Jogos Digitais: Desenvolvimento de um Agente Autônomo por Neuroevolução com NEAT  
**Autor:** Mohamed Omar Rahal  
**Duração estimada desta versão integral:** 20 a 25 minutos, sem contar perguntas. Se a banca determinar um limite menor, corte exemplos e detalhes de implementação, mantendo problema, método, resultado, limitações e conclusão.

Este roteiro acompanha a ordem dos seis capítulos do trabalho e segue o estilo do roteiro de TCC1: a fala explica cada ideia em linguagem oral, usa exemplos, faz perguntas para conduzir a apresentação e indica a passagem de um assunto ao seguinte. As falas entre aspas são texto-base; adapte a entonação e não precisa decorá-las palavra por palavra. Leia também as indicações de slide e as dicas antes de ensaiar.

## Como usar este roteiro

- **Fala:** texto sugerido para dizer em voz alta.
- **No slide:** o que mostrar enquanto fala. Evite ler tabelas cheias de texto.
- **Dica de apresentação:** ponto que merece ênfase ou cuidado.
- **Transição:** frase que liga o capítulo atual ao próximo.

## Antes de começar: estrutura sugerida dos slides

1. **Abertura:** título, identificação e uma frase que antecipe o que foi desenvolvido.
2. **Introdução:** contexto dos jogos, problema e pergunta de pesquisa.
3. **Objetivos:** objetivo geral e objetivos específicos, apresentados como etapas do trabalho.
4. **Fundamentação:** agentes autônomos, redes neurais, recorrência e algoritmo NEAT.
5. **Metodologia:** classificação da pesquisa, Mundo 1-1, ferramentas e computador utilizado.
6. **Sistema:** ciclo percepção–decisão–ação, arquitetura e diagramas do protótipo.
7. **Percepção e controle:** matriz de entrada, representação dos elementos e sete ações possíveis.
8. **Avaliação:** função de *fitness* e o que ela recompensa ou penaliza.
9. **Experimentos:** linha do tempo com as mudanças investigadas e a motivação de cada etapa.
10. **Resultados:** principais dificuldades e avanços até o EXP-011.
11. **Resultado principal:** configuração e conclusão da fase no EXP-012.
12. **Validação:** evidências relacionadas aos objetivos específicos.
13. **Conclusão:** resposta à pergunta, limites do estudo e trabalhos futuros.
14. **Fechamento:** referências centrais e agradecimento; mantenha a bibliografia completa no documento escrito.

Não tente colocar todos os diagramas e tabelas do TCC nos slides. Selecione os recursos visuais que ajudam a explicar o ciclo do sistema, a sequência experimental e o resultado principal.

---

# Fala completa sugerida

## 1. Apresentação e visão geral — cerca de 40 segundos

**No slide:** título, seu nome, curso e orientador.

“Bom dia/boa tarde. Meu nome é Mohamed Omar Rahal e apresento o Trabalho de Conclusão de Curso intitulado *Aprendizado de Máquina em Jogos Digitais: Desenvolvimento de um Agente Autônomo por Neuroevolução com NEAT*.

O trabalho desenvolve e avalia um agente autônomo para controlar o personagem de *Super Mario Bros.*. O agente recebe uma representação numérica do ambiente e utiliza uma rede neural recorrente, cujos pesos e cuja topologia são evoluídos pelo algoritmo NEAT. O cenário experimental foi a fase Mundo 1-1.”

## 2. Capítulo 1 — Introdução, problema, justificativa e objetivos — cerca de 2 minutos

**No slide:** problema em uma frase e, depois, os objetivos. Não comece ainda explicando NEAT em detalhes; primeiro deixe claro o que o agente precisa fazer.

“Quando pensamos em jogos digitais, normalmente pensamos em entretenimento. Mas, para a Computação, eles também podem funcionar como ambientes de pesquisa. Um jogo tem regras definidas, objetivos claros e situações que podem ser repetidas. Isso permite observar o que um agente fez e medir até onde conseguiu avançar.

Pensemos em uma situação simples: o personagem está correndo e encontra um buraco. Ele precisa perceber o obstáculo e escolher quando saltar. Se agir cedo ou tarde demais, pode cair. Em uma fase também há canos, inimigos e mudanças no terreno. Portanto, o agente precisa transformar informações do cenário em decisões de controle. Esse é o ciclo de percepção, decisão e ação.

O problema investigado foi: de que maneira a neuroevolução de redes neurais artificiais por meio do algoritmo NEAT pode produzir um agente autônomo capaz de aprender estratégias de navegação e concluir uma fase de um jogo de plataforma a partir das informações sensoriais disponíveis no ambiente?

A justificativa do estudo está em investigar se uma rede neural pode desenvolver uma política de controle por meio de avaliações sucessivas, em vez de programarmos à mão cada resposta para cada obstáculo. Para isso, construí um protótipo que integra o jogo, obtém informações do estado do ambiente, transforma essas informações em entradas da rede, seleciona ações e avalia cada indivíduo por uma função de aptidão. Também registro a sequência de experimentos, inclusive as dificuldades encontradas e as decisões que levaram às configurações seguintes.

O objetivo geral foi desenvolver e avaliar um agente autônomo baseado em uma rede neural recorrente, utilizando o NEAT para evoluir seus pesos e sua topologia, com a finalidade de navegar em *Super Mario Bros.* e concluir a fase experimental.

Para alcançar o objetivo geral, defini quatro objetivos específicos. Primeiro, integrar o jogo ao protótipo para obter informações e executar ações. Segundo, representar elementos do cenário e inimigos como entradas da rede. Terceiro, implementar a neuroevolução com NEAT para evoluir pesos e topologia. E quarto, avaliar as métricas produzidas e verificar se o melhor indivíduo conseguia concluir a fase.”

**Dica de apresentação:** faça uma pausa depois da pergunta de pesquisa. Em seguida, apresente o objetivo geral e os quatro objetivos como etapas que respondem à pergunta.

**Transição:** “Para explicar as escolhas do projeto, o trabalho apresenta os fundamentos teóricos que sustentam o agente e o método de evolução.”

## 3. Capítulo 2 — Fundamentação teórica — cerca de 3 minutos

**No slide:** mostre uma sequência visual simples: regras fixas → aprendizado → rede recorrente → NEAT. Essa sequência resume a lógica do capítulo.

“Por que escolher jogos para estudar agentes? Porque o jogo oferece um ambiente virtual em que as regras e o objetivo são conhecidos. Em uma tarefa física, testar milhares de tentativas poderia ser caro ou arriscado. No ambiente de jogo, posso repetir avaliações e registrar o que aconteceu. No meu caso, o objetivo observável é avançar e chegar ao final do Mundo 1-1.

O capítulo também explica os agentes autônomos e apresenta abordagens determinísticas, como máquinas de estados finitos. Pensem em um guarda que patrulha enquanto não vê o jogador e passa a perseguir quando o vê. Esse comportamento é útil e simples, mas suas regras foram definidas previamente pelo desenvolvedor. No meu trabalho, o objetivo é investigar uma alternativa em que a política de controle emerge da avaliação e da evolução das redes, sem escrever manualmente uma regra para cada obstáculo.

Para explicar como o agente processa informação, apresento Redes Neurais Artificiais, Perceptron e redes multicamadas. Podemos pensar nas entradas como informações fornecidas ao sistema; os pesos representam a influência dessas informações; e as saídas correspondem às decisões. Essa explicação é a base conceitual. A rede final do agente não é um Perceptron simples nem uma MLP treinada por retropropagação.

A arquitetura escolhida foi recorrente. Em uma rede *feed-forward*, a informação segue das entradas para as saídas em cada processamento. Em uma rede recorrente, o estado interno pode preservar informação entre etapas. Uma analogia simples é comparar uma decisão tomada sem lembrar o passo anterior com uma decisão que conserva parte desse histórico. Isso pode ser útil em uma tarefa sequencial como navegar, mas é importante dizer que não fiz um experimento de ablação para medir isoladamente o ganho da recorrência.

Mas como os pesos e a estrutura da rede são ajustados? Neste projeto, pelo processo de neuroevolução. Imagine uma população de redes tentando realizar a tarefa. Cada rede recebe uma avaliação; as características dos indivíduos com melhor resultado têm maior chance de contribuir para as próximas gerações. O NEAT também pode alterar a topologia, incluindo nós e conexões.

O capítulo explica três mecanismos do NEAT. A especiação agrupa genomas semelhantes e ajuda estruturas novas a competir com outras parecidas. Os números de inovação registram historicamente genes estruturais e auxiliam o alinhamento durante o cruzamento. A complexificação incremental permite começar com estruturas menores e ampliá-las durante a evolução.

Por fim, apresento métricas para acompanhar tanto o desempenho quanto a estrutura da população. Não basta observar apenas o maior *fitness*: também considero média, dispersão, espécies, nós, conexões, tempo, progresso e conclusão. Essas medidas ajudam a descrever aspectos diferentes do processo.”

**Nota ao apresentador:** explique que o Perceptron e a MLP aparecem para construir a base conceitual; a arquitetura usada no agente final é recorrente, evoluída pelo NEAT.

## 4. Capítulo 3 — Materiais e métodos — cerca de 2 minutos

**No slide:** ambiente, fase, ferramentas e hardware. Se houver um quadro metodológico, mostre apenas a etapa que estiver explicando.

“Como classificar esta pesquisa? Ela é aplicada porque desenvolve uma solução computacional para uma tarefa específica; é experimental e de desenvolvimento tecnológico porque implementa um artefato e avalia seu comportamento; e é predominantemente quantitativa porque registra métricas numéricas. A observação visual dos melhores indivíduos complementa essa análise, mas não é uma validação estatística.

O ambiente experimental foi o jogo *Super Mario Bros.*, disponibilizado ao protótipo pela biblioteca `gym-super-mario-bros`, em integração com Gymnasium e `nes-py`. Foi utilizada a fase Mundo 1-1. O computador empregado tinha processador AMD Ryzen 5 5600X, 16 GB de memória RAM e Windows 11.

O objeto de estudo é o agente autônomo: a integração com o ambiente, o sistema de percepção, a rede neural que escolhe ações e o processo NEAT que evolui seus genomas.

A coleta foi automatizada. O sistema obtém informações do estado interno do ambiente, forma a representação sensorial e registra as métricas do treinamento em arquivos CSV. Entre os dados analisados estão melhor *fitness*, *fitness* médio, desvio padrão, quantidade de espécies, quantidade de nós e conexões do melhor genoma, tempo de processamento e progresso. Também é registrada a conclusão da fase.

A análise combina as métricas, a comparação das etapas experimentais e a execução visual dos melhores indivíduos. Como algumas etapas alteraram a função de *fitness*, os valores absolutos não são comparados como se tivessem a mesma escala. É como comparar pontuações de jogos diferentes: o número sozinho não garante que a medida tenha o mesmo significado. Por isso, também observo progresso, morte, comportamento e conclusão.”

**Transição:** “Com o cenário e a forma de avaliação definidos, passo agora a mostrar como o protótipo foi organizado e como uma rede transforma a percepção em ação.”

## 5. Capítulo 4 — Desenvolvimento do protótipo — cerca de 5 minutos

**No slide:** use o diagrama de atividades como imagem principal; depois, se o tempo permitir, mostre o diagrama de classes ou sequência. Evite ler a lista de requisitos um por um.

### 5.1 Visão geral e requisitos

“Agora, como essas ideias aparecem no sistema? O protótipo executa um ciclo. Primeiro, inicia ou reinicia o ambiente. Depois, obtém as informações do estado, prepara as entradas, ativa a rede, escolhe uma ação e a envia ao jogo. O ambiente muda, o sistema lê o novo estado e calcula a avaliação. O ciclo se repete até o episódio terminar.

Os requisitos funcionais dizem o que o sistema precisa fazer: interagir com o jogo, avaliar genomas, calcular *fitness*, registrar métricas, salvar *checkpoints* e preservar os melhores indivíduos. Os requisitos não funcionais tratam de aspectos como execução e organização dos resultados. As regras de treinamento especificam como um episódio termina e como o resultado é associado ao genoma.”

**Dica:** não leia todos os requisitos. Dê dois exemplos funcionais e explique que as regras de avaliação tornam o processo consistente.

### 5.2 Função de aptidão

“Como o algoritmo decide qual indivíduo teve melhor desempenho? A função de *fitness* converte o resultado do episódio em uma pontuação. Na configuração final, o valor-base é o progresso horizontal máximo em relação à posição inicial, limitado a zero.

Se o agente conclui a fase, recebe um bônus de 10.000 pontos e é descontado um ponto por salto. Se não conclui, são aplicadas penalizações de 100 pontos para morte e de 100 pontos para estagnação, quando cada condição ocorre. A conclusão recebe prioridade sobre o simples avanço parcial.

Por exemplo, se dois indivíduos avançam distância semelhante, mas um conclui a fase, o bônus de 10.000 faz a conclusão ser priorizada. Morte e estagnação recebem penalizações de 100 pontos; quando há conclusão, também se desconta um ponto por salto. Essa é a configuração final do EXP-012. Nas versões exploratórias, a recompensa variou, então não comparo diretamente suas pontuações como se fossem equivalentes.”

### 5.3 Arquitetura, diagramas e execução

“Para documentar essa organização, apresento três diagramas. O de atividades mostra o processo de ponta a ponta; nele, as avaliações da população aparecem em paralelo. O de classes mostra como os principais componentes se relacionam. O de sequência acompanha uma avaliação individual: a rede é ativada, a ação é enviada ao ambiente, o episódio avança e o *fitness* retorna ao processo evolutivo.

A avaliação paralela permite executar indivíduos em processos independentes, cada um com sua instância do ambiente. Mas paralelizar não significa que as gerações evoluem sem coordenação: o NEAT precisa reunir as avaliações da população para decidir a próxima geração.”

### 5.4 Tecnologias e organização dos módulos

“Na implementação, Python integra os componentes. `gym-super-mario-bros`, Gymnasium e `nes-py` permitem controlar o jogo; `JoypadSpace` e `SIMPLE_MOVEMENT` delimitam o espaço de ações. `neat-python` implementa o processo evolutivo e as redes recorrentes. NumPy manipula dados numéricos, enquanto Pandas e Matplotlib apoiam a análise e visualização das métricas.

Os módulos são separados por responsabilidade: ambiente, sensores, avaliação, evolução, métricas e análise. Cada experimento guarda métricas, configurações, metadados, *checkpoints* e genomas. Essa organização permite analisar os resultados e retomar treinamentos.”

### 5.5 Percepção, entradas e ações

“O que a rede enxerga? Ela não recebe a tela em pixels. O protótipo consulta o estado interno do jogo e monta uma matriz espacial baseada em *tiles*. Na configuração final, são 13 linhas por 13 colunas. Como 13 vezes 13 é 169, essa matriz se transforma em 169 entradas para a rede. Os valores codificam vazio, elemento sólido e inimigo.

A rede produz sete valores de saída. Podemos imaginar que cada saída representa a preferência da rede por uma ação. O sistema compara os sete valores e escolhe o maior; esse índice corresponde à ação enviada ao ambiente. A ação é repetida por cinco *frames*, e então o ciclo de percepção e decisão continua.”

**Transição:** “Com o protótipo especificado, o capítulo seguinte analisa como as alterações feitas ao longo dos experimentos afetaram o comportamento.”

## 6. Capítulo 5 — Análise dos resultados — cerca de 6 minutos

**No slide:** use uma linha do tempo simples com EXP-001, EXP-003, EXP-005, EXP-006–008, EXP-009–011 e EXP-012. Depois mostre os gráficos principais, sem reproduzir todas as tabelas.

### 6.1 Métricas e estratégia experimental

“Como saber se o processo está melhorando? O capítulo acompanha várias métricas. O melhor *fitness* mostra o indivíduo mais bem avaliado; média e desvio ajudam a entender a população; espécies descrevem a diversidade; nós e conexões mostram mudanças estruturais; tempo indica custo; e progresso e conclusão relacionam a pontuação à tarefa no jogo.

A sequência começou com uma configuração de referência. A cada limitação observada, investiguei uma alternativa: percepção, especiação, estagnação, interação com inimigos, histórico de ações e função de *fitness*. Em algumas etapas, retomei um *checkpoint* e continuei o treinamento para verificar se mais gerações ajudariam. A sequência é exploratória; nem todas as comparações isolam uma única variável. Isso será especialmente importante ao interpretar o EXP-012.”

### 6.2 Evolução da percepção e superação de obstáculos

“No EXP-001, o agente começou a progredir, mas ficou bloqueado diante de um cano. O EXP-002 trouxe avaliação paralela. Isso melhora a forma de processar a população, mas não dá informação nova ao agente. Por isso, o problema de percepção continuou.

Então, o que aconteceria se o agente recebesse uma representação mais explícita do cenário? No EXP-003 foi introduzida uma matriz 5 por 5. Com esse contexto espacial, os agentes superaram canos e chegaram a regiões antes não alcançadas. Em uma continuação de 150 gerações, um indivíduo avançou por obstáculos e buracos até uma região próxima do final, mas ainda não concluiu a fase.

Essa sequência mostrou que fornecer informação espacial relevante pode ajudar, mas uma matriz pequena ainda deixa limitações quanto ao alcance e à interpretação do cenário.”

### 6.3 Especiação e diversidade

“Depois da percepção, investiguei a diversidade. No NEAT, o `compatibility_threshold` influencia quais genomas são agrupados na mesma espécie. No EXP-004, reduzi o limiar para 2,5, mas a população permaneceu em uma espécie. No EXP-005, o limiar foi reduzido para 1,5 e apareceram múltiplas espécies.

O aumento da diversidade e do *fitness* não eliminou sozinho os bloqueios do comportamento. Mesmo com continuação do treinamento, voltou a ocorrer bloqueio em estruturas elevadas. Isso demonstra que diversidade evolutiva é uma característica do processo, mas não garante automaticamente uma política de navegação melhor.”

### 6.4 Estagnação e interação com inimigos

“Mesmo com mais espécies, o agente podia ficar parado. Então, nos EXP-006 a EXP-008, investiguei estagnação e interação com inimigos. No EXP-006, acrescentei `stagnation_ratio`: uma entrada que informa quanto tempo relativo passou sem progresso. Ela dá um sinal para a rede, mas não muda diretamente o *fitness*.

No EXP-007, além do sensor, a função de aptidão passou a penalizar estagnação. O limite era 180 *frames* e a penalização, 100 pontos. Mesmo assim, ainda foram observadas dificuldades de temporização diante de inimigos.

O EXP-008 adicionou informações de aproximação de inimigos. Foram observadas algumas evasões corretas, porém o comportamento permaneceu inconsistente e uma continuação voltou a apresentar estagnação. As interações foram discutidas qualitativamente: inimigos derrotados e blocos quebrados não foram contabilizados como métricas do estudo.”

### 6.5 Experimentos exploratórios EXP-009, EXP-010 e EXP-011

“Como as etapas anteriores ainda não concluíram a fase, também investiguei alternativas de recompensa e informação de ação. No EXP-009, o indivíduo melhorou inicialmente, entrou em platô e realizou um salto antecipado antes de cair em um buraco.

O EXP-010 testou uma função de *fitness* híbrida, com progresso e penalização por estagnação. O agente avançou mais, mas não concluiu. No EXP-011, a ação anterior foi acrescentada como informação para a rede; também não houve conclusão.

Essas experiências foram úteis para orientar a configuração final, mas não são tratadas como prova de que cada alteração, isoladamente, tenha causado o resultado posterior.”

### 6.6 Configuração final e resultado do EXP-012

“Depois dessas tentativas, cheguei ao EXP-012, que reuniu uma representação espacial maior, de 13 por 13, ou 169 entradas; uma população de 300 indivíduos; uma rede recorrente; e um treinamento mais longo. Essa configuração também usa a função final de *fitness* com bônus de conclusão.

O experimento ocorreu em duas etapas: a execução inicial chegou aproximadamente à geração 363; depois, o treinamento foi retomado de um *checkpoint* próximo da geração 360 e prosseguiu até a geração 893. Por isso, o gráfico apresentado destaca a continuação e o trecho final.

O que vemos no gráfico? Durante muitas gerações, o melhor *fitness* fica em platô, aproximadamente entre 2.300 e 2.800 no trecho descrito. Próximo ao final aparece um indivíduo com *fitness* 13.121, que conclui a fase. O salto ocorre porque a função acrescenta 10.000 pontos para a conclusão; portanto, não representa apenas um pequeno avanço horizontal.

A execução visual permite acompanhar o percurso e conferir que o indivíduo alcançou a bandeira. Mas o que ela não permite concluir? Não permite calcular uma taxa estatística de sucesso. Além disso, como matriz, população e orçamento foram reunidos na configuração final, não consigo atribuir o resultado a um componente isolado.”

### 6.7 Síntese e validação dos objetivos

“Ao olhar para a sequência como um todo, vemos que cada grupo de experimentos respondeu a uma limitação: primeiro a percepção; depois a diversidade; depois estagnação e inimigos; e por fim as alternativas de recompensa e ação anterior. Essa progressão orientou a consolidação do EXP-012.

A validação relaciona cada objetivo às evidências. A integração aparece desde os primeiros experimentos, pois o protótipo obtinha o estado e enviava ações. A percepção foi desenvolvida das representações iniciais até a matriz 13 por 13. A neuroevolução foi acompanhada por *fitness*, espécies, nós e conexões. E a avaliação combinou métricas com a verificação de conclusão.

O objetivo geral é considerado atendido no cenário experimental: o melhor indivíduo do EXP-012 concluiu o Mundo 1-1. Esse atendimento não equivale a demonstrar generalização para outras fases ou desempenho consistente em múltiplas execuções.”

## 7. Capítulo 6 — Conclusões, limitações e trabalhos futuros — cerca de 2 minutos

“Chegando à conclusão, retomo a pergunta inicial: foi possível desenvolver um agente recorrente evoluído pelo NEAT que concluísse a fase? Nas condições avaliadas, sim: o protótipo integrou percepção, decisão, ação, evolução e registro, e um indivíduo do EXP-012 concluiu o Mundo 1-1.

Mas isso significa que a rede funciona em qualquer fase? Não. O treinamento avaliou uma fase específica. Também não foram feitas múltiplas execuções independentes suficientes para estimar frequência de sucesso, média ou desvio padrão. E como a configuração final reuniu várias alterações, não consigo separar a contribuição de cada componente.

Por isso, os próximos passos são testar outras fases e cenários que não fizeram parte do treinamento; repetir a avaliação com sementes diferentes; calcular estatísticas de desempenho; e fazer ablações, mudando um componente por vez. Também proponho aperfeiçoar a percepção de movimento, incluir novas métricas de interação e estudar maneiras de reduzir o custo computacional.

Portanto, a conclusão sustentada pelo trabalho é que o NEAT produziu um indivíduo capaz de concluir a tarefa nas condições avaliadas. Isso demonstra viabilidade para o cenário estudado; generalização e consistência continuam como questões em aberto.”

## 8. Encerramento — cerca de 20 segundos

“Em resumo, desenvolvi um agente recorrente evoluído pelo NEAT, integrei-o ao Mundo 1-1 de *Super Mario Bros.* e analisei uma sequência de experimentos até obter um indivíduo que concluiu a fase. Também delimitei as conclusões e indiquei avaliações necessárias para verificar generalização e consistência. Agradeço a atenção e fico à disposição para as perguntas.”

---

# Perguntas prováveis da banca com respostas de estudo

## Sobre tema e fundamentação

### 1. Por que escolheu esse tema?

“Porque jogos de plataforma oferecem uma tarefa com regras, estados observáveis e objetivo claro. Isso permite desenvolver um agente e acompanhar sua evolução por métricas, além de observar o comportamento no próprio ambiente.”

### 2. Por que os jogos são úteis como ambiente de pesquisa?

“Eles permitem construir cenários controlados, com ações e condições de término definidas. No meu trabalho, isso tornou possível observar progresso e verificar a conclusão da fase.”

### 3. Por que você cita Adams?

“Adams fundamenta a discussão sobre jogos como sistemas com regras, objetivos e interação, além de apoiar a caracterização dos jogos de plataforma. Essa fonte aparece no contexto conceitual, não para justificar parâmetros do código.”

### 4. Por que você cita Huizinga em um TCC de Computação?

“Huizinga contribui com uma perspectiva histórica e cultural do jogo e da relação entre jogo, regras, tempo e espaço. É uma contextualização; os fundamentos técnicos do agente vêm de fontes de IA, redes neurais e NEAT.”

### 5. Por que cita Samuel (1959)?

“Samuel é um antecedente histórico de aprendizado de máquina aplicado a jogos. A citação situa a evolução da área, mas o método dele não é o mesmo que usei.”

### 6. Por que explica Perceptron e MLP se o agente final é recorrente?

“Porque esses modelos introduzem os conceitos de neurônio, pesos, entradas, camadas e propagação. Em seguida, o texto diferencia essa base da rede recorrente efetivamente usada no agente.”

### 7. Por que cita Rosenblatt e Rumelhart et al.?

“Rosenblatt fundamenta historicamente o Perceptron. Rumelhart, Hinton e Williams fundamentam a explicação da retropropagação em redes multicamadas. Eu esclareço que não usei retropropagação para treinar o agente: usei neuroevolução com NEAT.”

### 8. Por que cita Elman?

“Elman (1990) é usado para fundamentar redes recorrentes simples e processamento de informação sequencial. A referência sustenta a explicação teórica da recorrência; o código confirma que o protótipo usou redes recorrentes.”

### 9. Por que cita Stanley e Miikkulainen? O que essa referência sustenta no capítulo de desenvolvimento?

“É o artigo original do NEAT. Ele fundamenta a evolução conjunta de pesos e topologia, a especiação, os números históricos de inovação e a complexificação incremental. No capítulo de desenvolvimento, sustenta o conceito do método. Já os módulos, o fluxo, os parâmetros e a integração concreta com o jogo são descritos conforme a implementação do meu protótipo, e não como se o artigo prescrevesse essas decisões.”

### 10. De onde vieram os detalhes do NEAT-Python?

“A base conceitual do NEAT vem de Stanley e Miikkulainen; a implementação foi realizada com a biblioteca `neat-python`, conforme a configuração e o código do projeto. Na apresentação, devo diferenciar a referência científica do algoritmo da ferramenta usada para executá-lo.”

### 11. Por que cita Galván e Mooney?

“O artigo discute a neuroevolução em redes neurais e suas tendências e desafios. Eu o uso para contextualizar o campo, enquanto Stanley e Miikkulainen é a fonte principal para o algoritmo NEAT específico.”

### 12. Por que cita Sutton e Barto se não usou aprendizado por reforço?

“A citação apresenta o aprendizado por reforço como uma abordagem de aprendizado em jogos. O método do meu agente é diferente: a otimização é feita por neuroevolução com NEAT.”

### 13. Por que cita Wurman et al.?

“É um exemplo de aplicação de aprendizado por reforço profundo em um jogo complexo, o Gran Turismo. Serve como contexto de IA em jogos, não como comparação direta com meu experimento.”

### 14. Por que cita Yannakakis e Togelius?

“O livro *Artificial Intelligence and Games* fundamenta o contexto de agentes, jogos como ambientes de pesquisa e o ciclo de percepção, decisão e ação. É uma referência geral da área de IA em jogos.”

### 15. Por que cita Rabin?

“A coletânea *Game AI Pro 2* é usada para discutir técnicas de IA aplicadas a jogos, como máquinas de estados e comportamentos de personagens. Não é a fonte da função de *fitness* do meu sistema.”

### 16. Por que cita Togelius, Karakovskiy e Baumgarten?

“O trabalho sobre a competição Mario AI oferece um exemplo de avaliação de agentes em ambientes semelhantes de plataforma e ajuda a contextualizar métricas de progresso e conclusão. Não determina os parâmetros usados no meu protótipo.”

### 17. Por que cita Kauten (2018)?

“Kauten é associado à biblioteca `gym-super-mario-bros`, que usei para disponibilizar o jogo para interação programática. Essa fonte identifica a ferramenta; o desenho do sensor, a função de aptidão e os resultados são decisões e evidências do projeto.”

### 18. Por que cita Wazlawick e Sampieri?

“Wazlawick fundamenta a classificação de pesquisa aplicada, experimental e de desenvolvimento em Computação. Sampieri, Collado e Lucio apoiam a abordagem quantitativa. Eles justificam a metodologia, não os resultados técnicos.”

### 19. Por que Newzoo aparece na fundamentação?

“É usada para contextualizar a relevância dos jogos digitais. Não sustenta afirmações sobre a capacidade do NEAT.”

### 20. Como sabe que suas referências sustentam o texto?

“Cada fonte deve estar ligada à afirmação que efetivamente fundamenta. Por exemplo, Stanley e Miikkulainen sustenta conceitos do NEAT; Kauten identifica a biblioteca de ambiente; Wazlawick apoia a classificação metodológica. As decisões específicas de implementação são descritas como decisões do projeto.”

## Sobre arquitetura e implementação

### 21. O que o NEAT evolui?

“Evolui os pesos das conexões e a topologia da rede, representados nos genomas. O desempenho de cada indivíduo no ambiente, convertido em *fitness*, orienta a evolução.”

### 22. Qual arquitetura foi usada: Perceptron, MLP ou RNN?

“O Perceptron e a MLP são apresentados na fundamentação. A arquitetura do agente final é recorrente. O NEAT evolui os pesos e a topologia dessa rede.”

### 23. Como funciona o ciclo do agente?

“O sistema lê o estado do ambiente, constrói a representação numérica, processa essa entrada pela rede, escolhe uma saída, executa a ação e avalia o episódio. O valor resultante é atribuído ao genoma.”

### 24. Por que não usou pixels?

“O objetivo era estudar percepção estruturada, decisão e neuroevolução, não visão computacional. A representação baseada no estado interno reduz a quantidade de dados e delimita o problema.”

### 25. O que significam as 169 entradas e as sete saídas?

“As entradas correspondem à matriz espacial 13 por 13 convertida em vetor. As sete saídas correspondem às ações discretas disponíveis; é selecionada a ação associada à maior ativação.”

### 26. Como funciona a função de *fitness*?

“O valor-base é o progresso horizontal máximo relativo à posição inicial, limitado inferiormente a zero. Na conclusão, soma-se o bônus de 10.000 e desconta-se um ponto por salto. Sem conclusão, aplicam-se penalizações de 100 por morte e 100 por estagnação, quando ocorrerem.”

### 27. Por que escolheu bônus de 10.000?

“Para tornar a conclusão prioritária em relação a apenas avançar bastante. É uma decisão da função final, não um valor universalmente ótimo. A escolha poderia ser comparada com outras em um estudo próprio.”

### 28. Por que os *fitness* de experimentos diferentes não são diretamente comparáveis?

“Porque algumas configurações alteraram a própria função de aptidão. Com escalas, bônus ou penalizações diferentes, o mesmo número deixa de representar a mesma coisa. Por isso analiso também progresso, morte, comportamento e conclusão.”

### 29. O que a avaliação paralela faz?

“Distribui avaliações de diferentes genomas em processos independentes, cada um usando sua instância do ambiente. Depois, o processo evolutivo reúne os resultados da população para seguir à geração seguinte.”

### 30. Por que usou uma rede recorrente?

“Porque a recorrência permite que o estado interno mantenha informação entre etapas, o que pode ser útil em uma tarefa sequencial. Mas não fiz uma comparação controlada que isolasse o benefício da recorrência.”

### 31. De onde vieram a matriz 13×13, a população de 300 e as sete ações?

“São decisões experimentais do protótipo, orientadas pela representação do ambiente, pela interface de ações e pelas observações das etapas anteriores. Não foram prescritas como valores ideais por uma única referência.”

## Sobre experimentos e resultados

### 32. O que os experimentos iniciais mostraram?

“A linha de base progredia, mas bloqueava em obstáculos. A representação espacial de 5 por 5 ajudou a superar canos e alcançar regiões mais avançadas. Ajustes de especiação aumentaram a diversidade, mas não removeram sozinhos o bloqueio. Os sensores e as penalizações de estagnação e de aproximação de inimigos revelaram outras limitações.”

### 33. O que ocorreu nos EXP-009, EXP-010 e EXP-011?

“Foram tentativas exploratórias. O EXP-009 alterou a recompensa de progresso e o melhor indivíduo saltou cedo e caiu em um buraco. O EXP-010 testou uma função híbrida, avançando mais, mas sem concluir. O EXP-011 forneceu a ação anterior como entrada adicional e também não concluiu a fase.”

### 34. Por que o EXP-012 teve o melhor resultado?

“Ele reuniu uma representação espacial maior, população de 300 indivíduos e treinamento mais extenso, aproveitando os aprendizados anteriores. Como várias características foram combinadas, não posso afirmar qual delas causou individualmente a conclusão.”

### 35. Por que o gráfico começa perto da geração 360?

“O EXP-012 teve uma execução inicial até aproximadamente a geração 363 e depois uma continuação retomada de *checkpoint* próximo da geração 360, que avançou até a geração 893. O gráfico destaca esse trecho final; isso não significa que as gerações anteriores não existiram.”

### 36. Quantas execuções concluíram a fase?

“O resultado documenta a conclusão pelo melhor indivíduo na avaliação descrita. Não foi feita uma campanha de múltiplas sementes para estimar taxa de sucesso, média ou desvio padrão. Portanto, não apresento esses resultados como consistência estatística.”

### 37. Por que não mediu inimigos derrotados e blocos quebrados?

“Essas métricas não foram contabilizadas de forma confiável durante os experimentos. Não incluo valores estimados. A interação foi analisada qualitativamente, e registrar essas contagens seria uma melhoria de instrumentação para estudos futuros.”

### 38. A avaliação visual é uma validação estatística?

“Não. É uma verificação qualitativa da execução de um indivíduo. Ela ajuda a confirmar o comportamento observado, mas não calcula frequência de sucesso nem demonstra consistência entre execuções.”

### 39. O agente generaliza para outras fases?

“Isso não foi testado. A conclusão está limitada ao Mundo 1-1 e às condições descritas.”

### 40. Por que não fez ablação?

“O estudo concentrou-se no desenvolvimento incremental do protótipo e na obtenção de uma solução para o cenário. Como várias alterações foram combinadas no EXP-012, um estudo de ablação é necessário para medir a contribuição individual de cada componente e foi indicado como trabalho futuro.”

### 41. O hardware determinou o sucesso?

“O hardware condiciona o tempo de execução e a capacidade de processamento. O estudo não comparou máquinas diferentes e não atribui a conclusão ao processador. A configuração foi registrada para caracterizar o ambiente experimental.”

### 42. O que faria de forma diferente com mais tempo?

“Executaria múltiplas sementes, testaria fases não vistas, faria ablações da matriz, da população e do orçamento evolutivo, registraria métricas adicionais de interação e compararia métodos sob condições equivalentes.”

## Pergunta difícil sobre autoria, fontes e uso de IA

### 43. Se perguntarem “você realmente leu essa referência?”

“Eu devo responder com sinceridade e demonstrar a relação da fonte com o trabalho. Por exemplo: Stanley e Miikkulainen fundamenta o NEAT; Elman fundamenta a explicação de recorrência; Kauten identifica o ambiente programável. Se não lembrar um detalhe bibliográfico, não devo inventar: posso explicar a ideia que usei e reconhecer que preciso conferir o dado específico.”

### 44. Se perguntarem por que um autor aparece no capítulo de desenvolvimento?

“A referência deve sustentar o conceito associado à implementação. Por exemplo, Stanley e Miikkulainen fundamenta o método NEAT usado no protótipo; isso não significa que o artigo tenha definido minha matriz 13 por 13 ou a estrutura dos meus módulos. Esses detalhes são decisões do projeto, documentadas no capítulo de desenvolvimento e no código.”

### 45. Como você declara o uso de Inteligência Artificial?

“Devo responder de acordo com o que ocorreu e com as regras da instituição. O trabalho declara o uso do ChatGPT como ferramenta de apoio à organização, revisão linguística, esclarecimento conceitual e sugestões de redação. A autoria, a verificação das fontes, as decisões técnicas, os dados e a responsabilidade pelos resultados são minhas.”

### 46. E se você não souber responder?

“Eu diria: ‘Essa análise não foi realizada diretamente neste trabalho. Com os dados que coletei, posso afirmar que...’. Depois explicaria apenas o que está sustentado pelas evidências. É melhor delimitar o resultado do que inventar uma resposta.”

## Resposta de abertura curta, caso a banca peça um resumo inicial

“Este trabalho desenvolveu e avaliou um agente autônomo para jogar o Mundo 1-1 de *Super Mario Bros.*. O agente utilizou uma rede neural recorrente evoluída pelo NEAT. O ambiente fornecia informações estruturadas, representadas no EXP-012 por uma matriz de 13 por 13, totalizando 169 entradas; a rede selecionava entre sete ações. Após uma sequência de experimentos, o melhor indivíduo do EXP-012 alcançou *fitness* 13.121 e concluiu a fase. Esse resultado demonstra viabilidade nas condições avaliadas, mas não comprova generalização nem consistência em múltiplas execuções.”

## Checklist de estudo

- [ ] Explicar a pergunta de pesquisa e o objetivo geral sem ler.
- [ ] Descrever Perceptron, MLP, rede recorrente e *feed-forward* em termos simples.
- [ ] Explicar o que o NEAT evolui e o papel da especiação.
- [ ] Descrever o ciclo de percepção, decisão, ação e avaliação.
- [ ] Justificar as 169 entradas, as sete saídas e a matriz 13×13.
- [ ] Explicar a fórmula de *fitness*, incluindo o bônus de 10.000 e penalizações.
- [ ] Resumir o que mudou nos EXP-001 a EXP-012, sem inventar resultados.
- [ ] Explicar por que os gráficos do EXP-012 destacam a continuação por volta da geração 360.
- [ ] Distinguir observação visual de avaliação estatística.
- [ ] Justificar as referências: especialmente Stanley e Miikkulainen, Elman, Kauten, Wazlawick e as referências de contexto.
- [ ] Reconhecer as limitações: uma fase, falta de múltiplas sementes e alterações combinadas na configuração final.
- [ ] Saber explicar que inimigos derrotados e blocos quebrados não foram medidos.
