---
area: Processos, grupos de processos e áreas de conhecimento
topico: "3"
assunto: Processos, grupos de processos e áreas de conhecimento
prioridade: alta
banca: CESGRANRIO
status: revisado
tags: [concurso, cesgranrio, processos, pmbok, kpi, cadeia-de-valor]
---

# 3. Processos, grupos de processos e áreas de conhecimento

[[2.7 Modelos e características|← 2.7 Modelos e características]] | [[4.1 Conceitos segmentos e mercado de tecnologia da informação|4.1 Gestão e Governança em TI →]] | [[2.4 PMBOK 7ª edição|Aprofundamento: PMBOK 7ª edição e EAP]]

> [!danger] Alta prioridade no corpus analisado
> O corpus local registra questões sobre **grupos de processos e sequência**, **EAP, caminho crítico e valor agregado**, além de **KPIs, cadeia de valor e desempenho**. A cobrança tende a apresentar um cenário e exigir a classificação correta da atividade ou do indicador.

## O que você DEVE manter e revisar

1. Processo transforma entradas em saídas por atividades coordenadas e deve gerar valor para um cliente ou stakeholder.
2. Os cinco grupos são: **iniciação, planejamento, execução, monitoramento e controle, encerramento**.
3. Grupos de processos **não são fases** nem uma sequência rígida sem sobreposição.
4. As dez áreas clássicas são: integração, escopo, cronograma, custos, qualidade, recursos, comunicações, riscos, aquisições e stakeholders.
5. A 7ª edição do PMBOK não eliminou grupos e áreas; eles continuam modelos utilizáveis por tailoring.
6. Eficácia é atingir o objetivo; eficiência relaciona resultado e recursos; efetividade observa o efeito real e sustentável.
7. KPI deve estar ligado a objetivo, fórmula, fonte, periodicidade, meta e responsável.

## 1. Conceito de processo

Um **processo** é um conjunto de atividades relacionadas que transforma entradas em saídas para produzir um resultado. Em gestão de negócios, normalmente atravessa funções e deve ser compreendido de ponta a ponta, a partir da necessidade do cliente até a entrega de valor.

```mermaid
flowchart LR
    A["Entrada"] --> B["Atividades e regras"]
    B --> C["Saída"]
    C --> D["Outcome/resultado"]
    D --> E["Valor para cliente ou organização"]
    F["Recursos e controles"] --> B
    G["Indicadores e feedback"] --> B
```

| Conceito | Significado | Exemplo |
|---|---|---|
| **Entrada** | item consumido ou transformado | solicitação de atendimento |
| **Atividade** | trabalho realizado | analisar e classificar a solicitação |
| **Saída (output)** | produto imediato do processo | chamado solucionado |
| **Outcome** | consequência do uso da saída | restauração do serviço |
| **Cliente** | quem recebe ou se beneficia | usuário interno ou externo |
| **Dono do processo** | responsável pelo desempenho ponta a ponta | gestor do processo de atendimento |
| **Controle** | regra ou mecanismo que reduz desvio | aprovação, validação ou segregação de função |

> [!warning] Pegadinha CESGRANRIO
> Processo não é sinônimo de departamento. Um processo como “atender pedido” pode atravessar vendas, crédito, estoque, faturamento e logística. A visão funcional observa silos; a visão por processos observa o fluxo ponta a ponta.

## 2. Processo, projeto e operação

| Aspecto | Processo de negócio | Projeto | Operação |
|---|---|---|---|
| Natureza | fluxo repetível que entrega resultado | esforço temporário e único | trabalho contínuo de sustentação |
| Objetivo | desempenho consistente e melhoria | criar mudança, produto ou resultado | manter o negócio funcionando |
| Exemplo | processar pedidos | implantar novo ERP | operar o ERP implantado |

Um projeto pode criar ou redesenhar um processo; depois, a operação executa esse processo repetidamente. “Processos de gerenciamento de projetos” são atividades gerenciais aplicadas ao esforço temporário e não devem ser confundidos com processos operacionais do negócio.

## 3. Hierarquia e arquitetura de processos

Os nomes variam entre organizações, mas uma decomposição comum é:

```text
Macroprocesso → Processo → Subprocesso → Atividade → Tarefa
```

- **macroprocesso**: conjunto amplo associado a objetivo organizacional;
- **processo**: fluxo ponta a ponta que entrega resultado identificável;
- **subprocesso**: parte significativa do processo;
- **atividade**: conjunto de ações com finalidade específica;
- **tarefa**: unidade detalhada de trabalho.

O nível é relativo ao escopo analisado. Uma “atividade” em mapa executivo pode ser tratada como processo em análise operacional detalhada.

## 4. Tipos de processos organizacionais

| Tipo | Finalidade | Exemplos |
|---|---|---|
| **Primários/finalísticos** | entregar valor diretamente ao cliente externo | produzir, vender, entregar, prestar serviço |
| **Apoio/suporte** | sustentar os processos primários e gerenciais | RH, infraestrutura, compras internas, TI |
| **Gerenciais/governança** | direcionar, medir, controlar e melhorar | estratégia, riscos, desempenho, conformidade |

> [!warning] Pegadinha CESGRANRIO
> “Importante” não significa “primário”. Segurança, RH e TI podem ser críticos e ainda atuar predominantemente como suporte. A classificação depende de como o processo participa da entrega de valor ao cliente no contexto analisado.

## 5. Grupos de processos de gerenciamento de projetos

Os grupos reúnem processos conforme a finalidade gerencial. Não são departamentos e não representam obrigatoriamente cinco fases cronológicas.

| Grupo | Pergunta central | Atividades e resultados típicos |
|---|---|---|
| **Iniciação** | Por que e com que autoridade começar? | termo de abertura, identificação inicial de stakeholders, autorização do projeto ou fase |
| **Planejamento** | O que será feito e como? | planos, baselines, estimativas, cronograma, orçamento, respostas a riscos |
| **Execução** | Como realizar o plano? | produzir entregas, liderar equipe, comunicar, adquirir e engajar stakeholders |
| **Monitoramento e controle** | Onde estamos e que adaptação é necessária? | medir, comparar com baselines, prever, validar/controlar, tratar mudanças |
| **Encerramento** | Como concluir e transicionar formalmente? | aceite, transferência, fechamento contratual, arquivos e lições aprendidas |

```mermaid
flowchart LR
    I["Iniciação"] --> P["Planejamento"]
    P --> E["Execução"]
    E <--> M["Monitoramento e controle"]
    M --> P
    E --> C["Encerramento"]
```

### 5.1 Como os grupos interagem

- planejamento pode ser revisto por elaboração progressiva;
- execução e monitoramento/controle ocorrem paralelamente;
- uma mudança aprovada pode exigir novo planejamento;
- em projeto multifásico, os grupos podem repetir-se em cada fase;
- encerramento também pode ocorrer ao final de uma fase ou contrato.

> [!warning] Pegadinhas CESGRANRIO
> - Monitoramento e controle não ocorre somente depois da execução: acompanha o trabalho e retroalimenta o planejamento.
> - Iniciação não cria o plano detalhado; ela autoriza e alinha em nível inicial.
> - Encerrar não é simplesmente interromper: envolve conclusão formal, transição e conhecimento.

## 6. Grupos de processos × fases × domínios

| Conceito | O que é | Exemplos |
|---|---|---|
| **Grupo de processos** | categoria gerencial por finalidade | planejamento, execução |
| **Fase** | divisão do ciclo de vida ligada à natureza da entrega/trabalho | concepção, construção, implantação |
| **Área de conhecimento** | perspectiva temática integrada ao projeto | escopo, riscos, custos |
| **Domínio de desempenho — PMBOK 7** | conjunto de atividades relacionadas crítico aos resultados | stakeholders, equipe, entrega, medição |

Uma fase de “implantação” pode conter iniciação da fase, planejamento, execução, monitoramento/controle e encerramento. Da mesma forma, o gerenciamento de riscos aparece em vários grupos.

> [!warning] Pegadinha CESGRANRIO
> Áreas de conhecimento não substituem grupos, e grupos não substituem fases. A matriz clássica cruza duas dimensões: **quando/para quê gerenciar** (grupo) e **o que gerenciar** (área).

## 7. As dez áreas de conhecimento

| Área | Finalidade | Distinção decisiva |
|---|---|---|
| **Integração** | coordenar partes, planos, trabalho, conhecimento e mudanças | visão do projeto como um todo |
| **Escopo** | definir e controlar trabalho e entregas necessários | produto × trabalho do projeto; evitar gold plating |
| **Cronograma** | definir, sequenciar, estimar e controlar o tempo | dependências, durações e caminho crítico |
| **Custos** | estimar, orçar e controlar recursos financeiros | orçamento e valor agregado |
| **Qualidade** | planejar e incorporar conformidade e adequação ao uso | prevenção, garantia/gestão e controle |
| **Recursos** | estimar, adquirir, desenvolver e gerenciar pessoas e recursos físicos | equipe e capacidade |
| **Comunicações** | planejar, produzir, distribuir, armazenar e monitorar informação | informação correta ao stakeholder adequado |
| **Riscos** | identificar, analisar, responder e monitorar incertezas | ameaças e oportunidades |
| **Aquisições** | comprar ou contratar externamente e administrar relações | make-or-buy, contratos e fornecedores |
| **Stakeholders** | identificar e engajar pessoas/grupos afetados ou influentes | poder, interesse, impacto e engajamento |

### 7.1 Integração: a área que conecta todas as outras

Integração inclui desenvolver o termo de abertura e o plano, dirigir o trabalho, gerenciar conhecimento, monitorar o trabalho, realizar controle integrado de mudanças e encerrar. Uma mudança de escopo pode afetar cronograma, custos, riscos, qualidade e contratos; por isso não deve ser avaliada isoladamente.

> [!warning] Pegadinha CESGRANRIO
> Controle integrado de mudanças não significa rejeitar mudança. Significa registrar, analisar impactos, decidir pela autoridade competente, atualizar documentos/baselines e comunicar a decisão.

### 7.2 Escopo, EAP e baseline

A **EAP/WBS** decompõe hierarquicamente o escopo total, orientada a entregas. O nível inferior é o **pacote de trabalho**. A baseline do escopo reúne, classicamente, declaração do escopo, EAP e dicionário da EAP.

O detalhamento completo, a regra dos 100% e as contas de controle estão em [[2.4 PMBOK 7ª edição#7. Estrutura Analítica do Projeto (EAP/WBS)|2.4 — EAP/WBS]].

### 7.3 Cronograma e caminho crítico

O método do caminho crítico identifica o caminho de maior duração na rede e, em condições usuais, determina a duração mínima do projeto.

```text
Folga total = Início tardio − Início cedo
            = Término tardio − Término cedo
```

Atividades no caminho crítico normalmente têm folga total zero. Se uma atividade crítica atrasar e nada for compensado, o término do projeto tende a atrasar.

Técnicas de compressão:

- **crashing**: acrescentar recursos/custo para reduzir duração;
- **fast tracking**: sobrepor atividades antes sequenciais, elevando risco de retrabalho.

> [!warning] Pegadinha CESGRANRIO
> Caminho crítico é o **mais longo em duração**, não o que contém mais atividades nem o mais caro. Pode mudar ao longo do projeto.

### 7.4 Custos e gerenciamento do valor agregado

| Sigla | Nome | Pergunta |
|---|---|---|
| **VP/PV** | valor planejado | quanto deveria estar realizado? |
| **VA/EV** | valor agregado | quanto do orçamento corresponde ao trabalho realizado? |
| **CR/AC** | custo real | quanto efetivamente foi gasto? |
| **ONT/BAC** | orçamento no término | qual o orçamento total aprovado? |

```text
VC/CV = VA − CR       positivo: abaixo do orçamento
VPr/SV = VA − VP      positivo: adiantado
IDC/CPI = VA ÷ CR     > 1: eficiência favorável de custo
IDP/SPI = VA ÷ VP     > 1: desempenho favorável de prazo
```

Exemplo: `VP = 100`, `VA = 80`, `CR = 90`.

- `VC = 80 − 90 = −10`: acima do custo para o trabalho realizado;
- `VPr = 80 − 100 = −20`: atrasado;
- `IDC = 0,89` e `IDP = 0,80`: ambos desfavoráveis.

## 8. Matriz dos 49 processos clássicos

Esta matriz corresponde ao modelo processual consolidado no PMBOK 6 e preservado como referência válida no ecossistema da 7ª edição.

| Área | Iniciação | Planejamento | Execução | Monitoramento e controle | Encerramento |
|---|---|---|---|---|---|
| **Integração** | Desenvolver termo de abertura | Desenvolver plano de gerenciamento | Orientar e gerenciar trabalho; gerenciar conhecimento | Monitorar/controlar trabalho; controle integrado de mudanças | Encerrar projeto ou fase |
| **Escopo** | — | Planejar escopo; coletar requisitos; definir escopo; criar EAP | — | Validar escopo; controlar escopo | — |
| **Cronograma** | — | Planejar cronograma; definir e sequenciar atividades; estimar durações; desenvolver cronograma | — | Controlar cronograma | — |
| **Custos** | — | Planejar custos; estimar custos; determinar orçamento | — | Controlar custos | — |
| **Qualidade** | — | Planejar qualidade | Gerenciar qualidade | Controlar qualidade | — |
| **Recursos** | — | Planejar recursos; estimar recursos das atividades | Adquirir, desenvolver e gerenciar equipe | Controlar recursos | — |
| **Comunicações** | — | Planejar comunicações | Gerenciar comunicações | Monitorar comunicações | — |
| **Riscos** | — | Planejar riscos; identificar; análises qualitativa e quantitativa; planejar respostas | Implementar respostas | Monitorar riscos | — |
| **Aquisições** | — | Planejar aquisições | Conduzir aquisições | Controlar aquisições | — |
| **Stakeholders** | Identificar stakeholders | Planejar engajamento | Gerenciar engajamento | Monitorar engajamento | — |

Distribuição por grupo: **2 iniciação + 24 planejamento + 10 execução + 12 monitoramento/controle + 1 encerramento = 49**.

> [!tip] Regra mental de prova
> Só há dois processos em iniciação: **termo de abertura** e **identificar stakeholders**. O único processo formal no grupo de encerramento é **encerrar projeto ou fase**.

## 9. PMBOK 7ª edição e a validade do modelo processual

Na 7ª edição, a estrutura principal mudou para **12 princípios** e **8 domínios de desempenho**, com foco em resultados, valor e tailoring. Isso não tornou inválidos os grupos de processos ou as áreas de conhecimento:

- grupos permanecem modelo disponível;
- conceitos das áreas aparecem distribuídos pelos domínios;
- a organização escolhe e adapta práticas conforme contexto;
- abordagens preditivas, adaptativas e híbridas podem ser adequadas.

> [!warning] Pegadinha CESGRANRIO
> “Não é mais a estrutura principal” não significa “foi abolido”. Se a questão mencionar PMBOK 7, não descarte automaticamente processos, EAP, cronograma ou valor agregado.

## 10. Cadeia de valor

A cadeia de valor representa como atividades da organização contribuem para entregar valor e obter vantagem. No modelo de Porter:

| Atividades primárias | Atividades de apoio |
|---|---|
| logística interna, operações, logística externa, marketing e vendas, serviço | infraestrutura da empresa, gestão de recursos humanos, desenvolvimento tecnológico, aquisição/suprimentos |

Atividades primárias participam mais diretamente da criação, comercialização, entrega e suporte da oferta. Atividades de apoio sustentam as primárias e a cadeia como um todo.

> [!warning] Pegadinha CESGRANRIO
> **Aquisição/procurement**, na cadeia de Porter, é atividade de apoio, mesmo quando compra insumos essenciais. “Serviço” pós-venda é atividade primária. Desenvolvimento tecnológico não se limita ao departamento de TI.

## 11. Desempenho: eficácia, eficiência, efetividade e produtividade

| Conceito | Pergunta | Exemplo |
|---|---|---|
| **Eficácia** | A meta foi atingida? | entregar 1.000 análises previstas |
| **Eficiência** | Qual a relação entre resultado e recursos? | produzir o mesmo usando menos horas |
| **Efetividade** | O resultado gerou efeito útil e sustentável? | análises reduziram incidentes reais |
| **Produtividade** | Quanto output foi produzido por unidade de recurso? | análises por analista/hora |
| **Economicidade** | Recursos foram obtidos com custo adequado, preservada a necessidade? | contratação vantajosa e suficiente |

Uma equipe pode ser eficaz e ineficiente: atinge a meta, mas consome recursos excessivos. Pode ser eficiente em produzir algo que não gera resultado relevante e, portanto, ter baixa efetividade.

## 12. Indicadores, métricas e KPIs

- **métrica**: medida quantitativa de uma característica;
- **indicador**: interpretação de uma ou mais medidas para apoiar decisão;
- **KPI**: indicador-chave ligado a objetivo crítico;
- **meta**: valor desejado para um período;
- **baseline**: referência contra a qual se compara desempenho.

Um bom KPI deve ter definição, fórmula, unidade, fonte, frequência, responsável, meta, limites e ação associada.

### 12.1 Direcionadores e resultados

| Tipo | Natureza | Exemplo |
|---|---|---|
| **Leading indicator/direcionador** | sinaliza condição que antecede o resultado | percentual de inspeções preventivas executadas |
| **Lagging indicator/resultado** | confirma efeito já ocorrido | número de falhas ou disponibilidade obtida |

### 12.2 Exemplos de fórmulas

```text
Taxa de retrabalho = itens retrabalhados ÷ itens concluídos × 100
Cumprimento de SLA = atendimentos no prazo ÷ atendimentos concluídos × 100
Produtividade = saídas conformes ÷ recurso consumido
Tempo de ciclo = momento da conclusão − momento do início
```

> [!warning] Pegadinha CESGRANRIO
> KPI não é qualquer número disponível. Indicador sem relação com objetivo ou sem ação possível pode ser métrica de vaidade. Além disso, média pode esconder variabilidade, filas e casos extremos.

## 13. Gestão e melhoria de processos

Um ciclo básico de gestão inclui:

1. identificar clientes, finalidade e limites;
2. modelar o processo atual (**AS-IS**);
3. medir desempenho e identificar causas/gargalos;
4. desenhar processo futuro (**TO-BE**);
5. implementar mudanças e controles;
6. monitorar resultados e melhorar continuamente.

Automatizar um processo ruim pode apenas acelerar desperdícios. Antes da automação, questione atividades sem valor, esperas, retrabalho, excesso de aprovações e transferências.

## 14. Quadro de prioridade

| Faixa | Conteúdo | Tratamento |
|---|---|---|
| **Alta no corpus** | grupos, áreas, EAP, caminho crítico e valor agregado | Dominar classificação e cálculos |
| **Alta no corpus** | KPIs, cadeia de valor, eficácia e eficiência | Aplicar a cenários organizacionais |
| **Alta para o edital atual** | relação PMBOK 7 × modelo processual | Evitar a falsa ideia de abolição |
| **Cobertura conceitual** | hierarquia, tipos e melhoria de processos | Reconhecer finalidade e sequência |

## Resumo de véspera

- [ ] Processo transforma entradas em saídas e deve produzir resultado/valor.
- [ ] Primário entrega valor; apoio sustenta; gerencial direciona e controla.
- [ ] Iniciação → planejamento → execução ↔ monitoramento/controle → encerramento.
- [ ] Grupos ≠ fases ≠ áreas ≠ domínios.
- [ ] Integração coordena impactos e mudanças entre as áreas.
- [ ] EAP decompõe escopo; caminho crítico é o caminho de maior duração.
- [ ] `VC = VA − CR`; `VPr = VA − VP`; índices acima de 1 são favoráveis.
- [ ] Eficácia = atingir; eficiência = relação com recursos; efetividade = efeito real.
- [ ] Leading antecipa; lagging confirma resultado.
- [ ] PMBOK 7 mudou a estrutura principal, mas preservou o modelo processual.

## Questões inéditas — estilo CESGRANRIO

### Questão 1

Durante um projeto, a equipe executa o trabalho planejado enquanto compara resultados com as baselines, analisa variações e submete mudanças ao processo integrado de decisão. Essa situação evidencia que

A) execução e monitoramento e controle podem ocorrer de forma concorrente e interativa.  
B) monitoramento e controle somente deve começar após toda execução terminar.  
C) grupos de processos são fases mutuamente exclusivas do ciclo de vida.  
D) toda variação deve ser corrigida sem avaliação de impacto.  
E) controle integrado de mudanças pertence exclusivamente ao encerramento.

> [!success]- Gabarito comentado
> **Resposta: A.** Execução e monitoramento/controle interagem durante o projeto; medições alimentam decisões e eventual replanejamento. Os grupos não são fases isoladas, e mudanças devem ser analisadas de modo integrado.

### Questão 2

Uma central atingiu a meta mensal de 5.000 atendimentos, mas consumiu o dobro das horas previstas e não reduziu o problema que motivava os chamados. A avaliação correta é que a central foi

A) eficiente e efetiva, pois alcançou o volume planejado.  
B) eficaz quanto ao volume, mas ineficiente e sem evidência de efetividade.  
C) ineficaz, porque eficácia e eficiência são necessariamente simultâneas.  
D) efetiva, porque produtividade e impacto são conceitos equivalentes.  
E) econômica, pois qualquer meta atingida comprova bom uso dos recursos.

> [!success]- Gabarito comentado
> **Resposta: B.** A meta de volume foi atingida, indicando eficácia nesse critério. O consumo excessivo evidencia ineficiência, e a ausência de redução do problema não demonstra efetividade. Os conceitos avaliam dimensões diferentes.
