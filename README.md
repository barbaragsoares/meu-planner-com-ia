# Meu Planner com IA

Projeto final **Meu plano, com meu assistente**, do bootcamp Santander — Crie seu Assistente de IA, na DIO.

## Problema e proposta

Quando uma meta ainda está vaga, é difícil definir o primeiro passo, estimar o trabalho e reagir a atrasos. Criei um Planner no Notion e cinco habilidades reutilizáveis que ajudam a esclarecer o objetivo, montar um plano de ação, encaixar as tarefas na rotina, prever obstáculos e revisar o progresso. O diferencial é poder usar o mesmo método com objetivos diferentes e ajustar o plano quando o tempo disponível muda.

## Ferramentas

- **Notion** — usei páginas, bases de dados e uma propriedade de relação para organizar o Planner. Criei as habilidades na IA do Notion com descrições que indicam quando usar cada uma e instruções que orientam a resposta. Executei os cinco testes no chat da IA do Notion.
- **ChatGPT** — usei como apoio para estruturar o caso fictício, elaborar as instruções e os pedidos de teste, revisar as respostas e preparar esta documentação.

## Estrutura do Planner

| Base | Propriedades | Uso |
| --- | --- | --- |
| **Meu planner com IA** (visão **Objetivos**) | Nome (título), Prazo (data), Status e Critério de sucesso (texto) | Registra o objetivo e como verificar se foi alcançado. |
| **Plano de ação** (visão **Tarefas**) | Nome (título), Objetivos (relação), Semana (número) e Status | Organiza as tarefas por semana e vincula cada tarefa ao objetivo correspondente. |

Na página do objetivo, a **Rotina** registra duas sessões de uma hora por semana. **Obstáculos e alternativas** reúne respostas a problemas de dados e à perda de uma sessão. O **Acompanhamento semanal** registra sessões realizadas, entregas concluídas, pendências e a próxima ação.

### Caso fictício

Planejar uma primeira versão de um painel no Power BI em quatro semanas, com até duas horas por semana. A base simulada contém mês, categoria de custo, Realizado e Forecast. O painel deve mostrar esses valores e o desvio em reais por mês e categoria, com totais que confiram com a planilha. A convenção adotada é **Desvio = Realizado − Forecast**. Um desvio positivo indica gasto acima do previsto.

| Semana | Tarefa cadastrada |
| --- | --- |
| 1 | Preparar a planilha simulada. |
| 2 | Importar a planilha no Power BI e padronizar as categorias de custo. |
| 3 | Calcular o desvio e montar a visualização de Realizado x Forecast. |
| 4 | Conferir os totais com a planilha e corrigir diferenças. |

![Plano de ação com quatro tarefas ligadas ao objetivo fictício de Forecast](imagens/plano-de-acao.webp)

## Habilidades e instruções

### 1. Esclarecer e registrar o objetivo

**Descrição** — Usar quando a pessoa quiser transformar uma ideia em objetivo claro ou definir o que vai entregar, até quando e como saberá se conseguiu.

1. Identificar o resultado desejado e aproveitar as informações fornecidas.
2. Fazer até três perguntas curtas se faltar algo essencial sobre o entregável, o prazo ou a verificação do sucesso.
3. Entregar um resumo pronto para o Planner com objetivo, entregável, prazo e critério de sucesso.
4. Identificar prazos e critérios sugeridos como sugestões e pedir confirmação.

### 2. Transformar o objetivo em plano de ação

**Descrição** — Usar quando houver um objetivo definido e for preciso dividi-lo em tarefas ordenadas e acompanháveis.

1. Identificar objetivo, entregável, prazo e critério de sucesso. Perguntar se faltar algo que impeça montar o plano.
2. Escrever tarefas concretas, começando com verbos e indicando o resultado de cada uma.
3. Ordenar pelas dependências e ajustar ao tempo disponível.
4. Apresentar etapa, tarefa, semana ou prazo e resultado esperado. Indicar a primeira ação.

### 3. Adaptar o plano à rotina

**Descrição** — Usar quando a pessoa precisar encaixar um plano nos horários disponíveis ou reorganizá-lo após uma mudança na rotina.

1. Identificar tarefas, prazo, horários disponíveis e mudanças na rotina.
2. Distribuir as tarefas em sessões, respeitando as dependências e dividindo atividades maiores.
3. Priorizar o essencial, indicar o que pode ser adiado e sinalizar risco ao prazo.
4. Apresentar semana, sessão, duração e tarefa. Indicar a próxima ação e explicar o que mudou.

### 4. Antecipar obstáculos e definir alternativas

**Descrição** — Usar quando for preciso identificar o que pode atrapalhar um plano e decidir como agir caso aconteça.

1. Considerar objetivo, plano, tempo e recursos. Identificar até três obstáculos plausíveis.
2. Indicar um sinal de alerta e uma medida de prevenção para cada obstáculo.
3. Propor uma alternativa concreta e explicar o impacto no prazo ou na entrega, se houver.
4. Organizar a resposta em tabela e justificar qual risco merece atenção primeiro.

### 5. Revisar o progresso

**Descrição** — Usar quando a pessoa quiser comparar o planejado com o concluído, identificar pendências e decidir o que priorizar.

1. Comparar o plano com o relato. Distinguir o que foi concluído, o que está pendente e o que precisa ser confirmado.
2. Identificar a causa do atraso e as tarefas que dependem da pendência.
3. Ajustar a próxima semana ao tempo disponível e sinalizar risco ao prazo.
4. Apresentar concluído, pendências e obstáculos, plano da próxima semana e próxima ação.

## Demonstração prática

Os resultados abaixo resumem as respostas obtidas no Notion com o caso fictício.

| Habilidade | Situação do teste | Resposta observada |
| --- | --- | --- |
| Esclarecer e registrar o objetivo | Pedido inicial para organizar a previsão das despesas e fazer um painel em quatro semanas. | Propôs uma primeira versão do painel em cerca de oito horas e critérios de conferência com a planilha. Deixou em aberto questões sobre período, campos, método e, opcionalmente, precisão. |
| Transformar o objetivo em plano de ação | Objetivo refinado, com Forecast já preenchido e duas sessões por semana. | Propôs oito sessões, da conferência inicial da planilha à revisão do painel. Adotou Realizado − Forecast e incluiu a validação por mês, categoria e total geral. |
| Adaptar o plano à rotina | A segunda sessão da semana 1 foi perdida. Restaram seis sessões. | Moveu a importação para a primeira sessão da semana 2, reservou tempo para conferir os totais e adiou elementos visuais extras se necessário. |
| Antecipar obstáculos e definir alternativas | O painel deveria caber em oito horas e ter totais conferidos. | Identificou inconsistências nos dados, excesso de escopo e erros no cálculo ou na agregação. Priorizou a consistência da planilha e propôs isolar divergências por mês ou categoria. |
| Revisar o progresso | Na semana 2, a importação e duas medidas foram concluídas. O Desvio e a conferência ficaram pendentes. | Colocou a medida de Desvio e a matriz na primeira sessão da semana 3, reservou a segunda para conferir os números e sinalizou atenção ao prazo. |

![Resumo exibido pelo Notion após testar a primeira habilidade](imagens/resumo-teste-notion.webp)

### Ajustes identificados nos testes

- O primeiro teste levantou dúvidas sobre o método de previsão. Nos testes seguintes, esclareci que o Forecast já vinha preenchido na planilha simulada.
- A adaptação à rotina respeitou as seis sessões restantes. A resposta poderia explicitar a duração de uma hora em cada linha da tabela.
- Na revisão, o Notion pediu confirmação do sinal do desvio porque a fórmula ficou fora daquele pedido. Uma próxima revisão pode levar a fórmula como contexto e incluir a preparação dos totais dentro das sessões disponíveis.

O painel serve como objetivo do estudo de caso. A demonstração cobre a organização do Planner e o funcionamento das habilidades com dados fictícios.
