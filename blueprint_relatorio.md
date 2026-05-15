# Atividade Ponderada UX/UI — Service Blueprint

**Aluno:** Matheus Henrique Scapolan Silva
**Projeto Zamp - Módulo 6 - INTELI 2026**  
**Persona:** Joana - Gerente de Operações SAC  
**Cenário:** Análise de picos anormais de sentimento em período de campanha do Burger King

---

## Parte 1 - Preparação: identificação das cinco faixas do Service Blueprint

O Service Blueprint é uma metodologia de design de serviços que expande o Customer Journey Map ao documentar, de forma sistemática e simultânea, as perspectivas do usuário e da organização. Conforme definido pela Interaction Design Foundation (IxDF, 2024), o Blueprint organiza os componentes do serviço em cinco faixas horizontais separadas por linhas de demarcação que distinguem o que é percebido pelo usuário daquilo que ocorre em segundo plano. A aplicação dessa metodologia ao projeto de PLN desenvolvido para a Zamp permite evidenciar a experiência da persona Joana e também as interdependências técnicas entre os processos visíveis e invisíveis que sustentam a solução.

A seguir, cada faixa é descrita e aplicada ao cenário específico escolhido para o Blueprint: Joana analisa picos anormais de sentimento durante um período de campanha do Burger King.

---

### Faixa 1 - Evidências físicas e digitais

As evidências são os artefatos tangíveis ou digitais com os quais a persona interage em cada etapa da jornada. No contexto do projeto para a Zamp, as evidências mapeadas são as seguintes:

- **Etapa de acesso à plataforma:** tela de login da interface web construída
- **Etapa de inserção de dados:** arquivo CSV contendo os tickets do período da campanha e o campo de upload disponível na interface
- **Etapa de análise:** painel de visualização analítica com gráficos de barras, scorecards de urgência e alertas visuais de risco jurídico
- **Etapa de exportação:** arquivo CSV ou PDF gerado com o histórico auditável dos tickets classificados, incluindo metadados de rastreabilidade

---

### Faixa 2 - Ações do cliente

As ações do cliente representam os passos que a persona Joana realiza de forma ativa para atingir seu objetivo dentro do sistema. A jornada é composta por quatro ações sequenciais:

1. **Acessar a plataforma** por meio de URL e credenciais corporativas
2. **Inserir os dados** por meio do upload do arquivo CSV com os tickets do BK coletados no período da campanha
3. **Analisar os resultados** exibidos pelo sistema, identificando picos anormais de sentimento, agrupamentos temáticos e alertas de escalada
4. **Salvar os resultados** por exportação direta de relatório ou download do arquivo gerado

Essas ações estão diretamente mapeadas nas User Stories **US01, US02, US03, US04 e US05** da documentação do projeto. A US01 corresponde à ordenação da fila por urgência; a US02, à consistência e reprodutibilidade da classificação, garantida pelo log de inferência no Backstage; a US03, à classificação em até 5 segundos; a US04, à visualização de tópicos por tema e período; e a US05, ao destaque visual de tickets com risco jurídico ou sanitário.

---

### Faixa 3 - Frontstage (software visível)

O Frontstage compreende tudo que o sistema exibe ou realiza de forma perceptível à persona durante cada ação:

| Etapa | O que o sistema exibe |
|---|---|
| Acesso | Tela de login com tempo de resposta esperado de ~1 segundo |
| Upload | Barra de progresso e feedback em tempo real sobre o processamento do arquivo |
| Análise | Gráficos de linha temporal de sentimento, gráficos de barras por tema, scorecards de urgência, alertas com destaque visual para tickets com risco jurídico |
| Exportação | Relatório gerado com botão de download disponível |

---

### Faixa 4 - Backstage (processos internos)

O Backstage compreende as operações que o sistema executa em resposta às ações da persona, mas que não são diretamente percebidas por ela:

| Etapa | Processo interno | Duração estimada | US coberta |
|---|---|---|---|
| Acesso | Autenticação JWT / OAuth | ~300ms | — |
| Upload | Parser do CSV + validação de schema + armazenamento no banco de dados | ~2s para 10.000 linhas | — |
| Análise — inferência | Inferência do modelo PLN + aplicação do léxico de termos críticos + geração de visualizações ordenadas por urgência | ≤5s por ticket | US01, US03, US05 |
| Análise — consistência | Versionamento do modelo PLN + log de inferência por ticket (timestamp, versão, score, classificação) garantindo que o mesmo texto produza o mesmo resultado em qualquer turno ou carga | ~50ms adicional por ticket | **US02** |
| Exportação | Concatenação de dados classificados, gráficos e logs de auditoria em arquivo estruturado | ~3s | US02, US05 |

A inclusão das estimativas de duração atende ao requisito da Parte 4, que recomenda tags de tempo para que a equipe de Engenharia de Software compreenda o impacto de cada processo interno sobre a experiência percebida no Frontstage. A US02 é coberta especificamente pelo processo de log de inferência no Backstage, que registra versão do modelo, score e classificação por ticket, garantindo reprodutibilidade auditável e eliminando a variabilidade interjuízes documentada por Kahneman (2011) em *Thinking, Fast and Slow* como característica intrínseca de classificações manuais repetitivas.

---

### Faixa 5 - Processos de suporte

Os processos de suporte são os sistemas de terceiros ou infraestruturas de segundo plano que habilitam o funcionamento das faixas anteriores:

| Etapa | Sistema de suporte |
|---|---|
| Autenticação | Identity Provider corporativo (Auth0 ou Azure Active Directory) — gestão de SSO |
| Upload e armazenamento | AWS S3 para armazenamento de arquivos + PostgreSQL para persistência |
| Inferência | Infraestrutura de GPU/CPU workers executando BERT ou DistilBERT via HuggingFace API |
| Exportação | ReportLab ou Pandas para geração de relatórios, monitorado por DevOps (Datadog / AWS CloudWatch) |

---

## Parte 2 e 3 - Mapeamento das linhas e execução do Blueprint

### Processo escolhido e persona

O processo principal escolhido para o Blueprint é a **análise de picos anormais de sentimento durante um período de campanha do Burger King**. Esse cenário foi selecionado por representar um caso de uso estratégico da solução de PLN que mobiliza simultaneamente as cinco faixas do Blueprint e está diretamente vinculado às dores e necessidades identificadas na persona Joana. A persona escolhida é **Joana**, Gerente de Operações de SAC da Zamp, persona principal do projeto conforme documentado na seção 2.1.1 da documentação de UX.

---

### Linha de interação

A Linha de Interação separa as Ações do Cliente da faixa de Frontstage. Ela representa o ponto em que a persona toca o sistema, seja por clique, upload ou download. Toda ação realizada por Joana que gera uma resposta visível do sistema atravessa essa linha. Segundo Bitner, Ostrom e Morgan (2008) no artigo *Service Blueprinting: A Practical Technique for Service Innovation*, publicado na California Management Review, a Linha de Interação é o principal ponto de diagnóstico de qualidade percebida, pois é onde a experiência do usuário é formada concretamente.

---

### Linha de visibilidade

A Linha de Visibilidade separa o Frontstage do Backstage. Tudo que ocorre abaixo dessa linha é invisível à persona Joana, mas é acionado diretamente por suas ações. As chamadas de API, a execução do modelo de PLN, a escrita no banco de dados e a geração de arquivos são exemplos de processos que ocorrem abaixo dessa linha. A correta demarcação dessa linha é fundamental para o design de software, pois permite identificar quais processos precisam de feedback visual intermediário para evitar que a persona perceba latência como falha.

---

### Linha de interação interna

A Linha de Interação Interna separa o Backstage dos Processos de Suporte. Ela representa as integrações entre os sistemas internos desenvolvidos pela equipe e os serviços de terceiros que os sustentam. Quando o módulo de autenticação do Backstage consulta o Azure AD, ou quando o modelo de PLN solicita inferência à HuggingFace API, essa comunicação atravessa a Linha de Interação Interna. Esse nível é relevante para a Engenharia de Software porque falhas nos Processos de Suporte se propagam para o Backstage e, eventualmente, para o Frontstage percebido pela persona.

---

## Parte 4 - Melhorias técnicas: tempo e pontos de falha

### Estimativas de duração nos processos de Backstage

| Processo | Duração estimada | Impacto no Frontstage |
|---|---|---|
| Autenticação JWT / OAuth | ~300ms | Aceitável; sem necessidade de feedback intermediário |
| Parser de CSV (10.000 linhas) | ~2s | Justifica exibição de barra de progresso |
| Inferência do modelo PLN | ≤5s por ticket (US03) | Justifica indicador de carregamento com tempo estimado |
| Geração do arquivo de exportação | ~3s | Justifica feedback visual antes da disponibilização do download |

O mapeamento dessas durações permite que a equipe de Engenharia de Software defina com precisão em quais momentos o Frontstage precisa exibir indicadores de progresso para que a persona Joana não interprete latência como erro do sistema. Essa correspondência entre tempo de processo e feedback visual é central para o cumprimento do critério de aceitação da US03, que estabelece mensurabilidade e monitoramento do tempo de classificação por logs de sistema.

---

### Pontos de falha identificados

| Ponto de falha | Causa | Consequência no Frontstage | Solução recomendada |
|---|---|---|---|
| Auth falha | Identity Provider externo indisponível | Tela de erro sem orientação | Mensagem de erro com orientação de suporte |
| CSV inválido | Schema incorreto ou campos ausentes | Upload rejeitado sem explicação | Mensagem descritiva indicando campos problemáticos |
| GPU indisponível | HuggingFace API com timeout > 5s | Spinner infinito na interface | Mensagem de timeout + opção de reprocessamento parcial |
| Export service falha | Erro no ReportLab / Pandas | Relatório não disponibilizado | Notificação ao usuário + opção de reexportação |

---

## Atividade individual - análise do wireframe e do Blueprint

### Pergunta 1 - Para quem os dados serão mostrados? *(30–50 palavras)*

A interface foi projetada para Joana, Gerente de Operações de SAC da Zamp, com familiaridade médio-alta com dashboards e ferramentas de reporting gerencial. As quatro etapas do wireframe, acesso, upload, análise e exportação, refletem as tarefas que ela precisa executar para transformar volumes de tickets em decisões operacionais e estratégicas.

---

### Pergunta 2 - Por que essa persona precisa ver esses dados? *(30–50 palavras)*

A função gerencial de Joana depende de visibilidade automatizada sobre urgência, sentimento e risco jurídico dos tickets para garantir escaladas corretas ao Jurídico, ao Marketing e à Diretoria. Conforme Davenport e Kirby (2016) em *Only Humans Need Apply*, a detecção precoce de padrões é o ganho central da automação inteligente.

---

### Pergunta 3 - Quais os tipos de dados que serão mostrados? *(30–50 palavras)*

São exibidos dados quantitativos (volume de tickets por urgência e taxa de escalada), dados temporais (séries históricas de sentimento ao longo da campanha do BK) e dados categóricos como sentimento, tema da reclamação, nível de urgência e variável booleana de detecção de risco jurídico pelo léxico de termos críticos.

---

### Pergunta 4 - Qual representação visual foi escolhida e por quê? *(30–50 palavras)*

O gráfico de linhas foi escolhido para dados temporais por comunicar tendências contínuas com clareza. Barras horizontais organizam temas categóricos. Scorecards sintetizam urgência quantitativa. Badges ativam atenção pré-atentiva nos tickets com risco jurídico, alinhando cada representação à tarefa específica da US correspondente.

---

### Pergunta 5 - Justifique o propósito dos elementos pensados para o layout. *(30–50 palavras)*

A hierarquia visual posiciona scorecards de urgência no topo para leitura imediata. As cores carregam função semântica, reservando vermelho para alertas críticos e jurídicos. Filtros por marca e período atendem análises segmentadas. A simplicidade estrutural reduz carga cognitiva em alta demanda, conforme Kahneman (2011) em *Thinking, Fast and Slow*.

---

## Aprendizado - do wireframe individual ao wireframe em grupo *(30–80 palavras)*

O wireframe individual mapeou as quatro etapas da jornada de Joana contemplando os processos de Backstage e os pontos de falha de forma mais detalhista, incorporando estimativas de tempo dos processos internos, rastreabilidade entre User Stories e faixas do Blueprint, e estados de erro visíveis no Frontstage.

Já o wireframe em grupo, foi um bom caminho de inicío para um "BrainStorm" das principais ideias relacionadas ao que foi desenvolvido na parte da atividade individual. Em grupo, definimos o cenário em que as faixas do Blieprint seria aplicado e também qual seria a principal Persona envolvida e, por fim, definimos os elementos de cada faixa de forma simples e curta, para depois ser explorada por cada indíviduo o grupo em suas partes individuais.

Para o protótipo de alta fidelidade, seria recomendável adicionar indicador de progresso com tempo estimado durante a inferência do modelo PLN e notificações em tempo real para tickets críticos recém-classificados.

---

## Referências

BITNER, M. J.; OSTROM, A. L.; MORGAN, F. N. Service blueprinting: a practical technique for service innovation. **California Management Review**, v. 50, n. 3, p. 66-94, 2008.

COOPER, A.; REIMANN, R.; CRONIN, D. **About Face: The Essentials of Interaction Design**. 3. ed. Indianapolis: Wiley, 2007.

DAVENPORT, T. H.; KIRBY, J. **Only Humans Need Apply: Winners and Losers in the Age of Smart Machines**. New York: HarperBusiness, 2016.

INTERACTION DESIGN FOUNDATION. **Service Blueprints: Everything You Need to Know**. IxDF, 2024. Disponível em: https://www.interaction-design.org/literature/topics/service-blueprint. Acesso em: 15 maio 2026.

KAHNEMAN, D. **Thinking, Fast and Slow**. New York: Farrar, Straus and Giroux, 2011.

WAKE, W. C. INVEST in Good Stories, and SMART Tasks. **XP123 Blog**, 2003. Disponível em: https://xp123.com/articles/invest-in-good-stories-and-smart-tasks. Acesso em: 15 maio 2026.
