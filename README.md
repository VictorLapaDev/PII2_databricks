# Análise de Churn: Terra Signal

Análise exploratória da carteira de clientes da **Terra Signal**, uma operadora de telecomunicações, para entender **quem cancela, quando cancela e quanto isso custa**. O trabalho percorre todo o fluxo de dados em camadas (Bronze, Silver e Gold) em um único notebook, e termina com conclusões e recomendações de retenção.

> Trabalho da disciplina PII2, Grupo [1]. Base de dados: `history.csv`, disponibilizada pela Databricks.

## Sumário

- [Objetivo](#objetivo)
- [Perguntas de negócio](#perguntas-de-negócio)
- [Principais resultados](#principais-resultados)
- [Arquitetura dos dados](#arquitetura-dos-dados)
- [Dicionário de dados](#dicionário-de-dados)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como executar](#como-executar)
- [Conclusões e recomendações](#conclusões-e-recomendações)
- [Limitações](#limitações)
- [Autoria](#autoria)

## Objetivo

Responder, com gráficos e indicadores, perguntas sobre o perfil de cancelamento (churn) da carteira, considerando tipo de contrato, serviços contratados, forma de pagamento, tempo de permanência, valor da parcela e renda. A análise também mede o impacto financeiro dos cancelamentos e aplica processamento de linguagem natural (VADER) nos feedbacks dos clientes.

## Perguntas de negócio

1. Qual é o panorama atual de cancelamentos e o impacto direto no faturamento mensal?
2. Quais tipos de contrato apresentam maior concentração de churn e perda de receita?
3. O tipo de serviço de internet influencia a evasão de clientes?
4. A forma de pagamento tem relação com o cancelamento?
5. Em que momento da jornada (tempo de permanência) o cliente tem maior risco de sair?
6. O valor da mensalidade ou a renda mensal do cliente determinam o cancelamento?
7. Quais combinações de contrato, internet e pagamento são os maiores focos de risco e de perda financeira?
8. O que os feedbacks textuais revelam sobre o sentimento e os motivos de cancelamento?

## Principais resultados

Base tratada: **5.633 clientes**, dos quais **1.503 cancelaram (26,7%)**.

| Tema | Resultado |
|---|---|
| Impacto financeiro | US$ 112.137 de fatura mensal perdida (cerca de US$ 1,35 milhão por ano). Quem cancelou pagava mais: US$ 74,61 contra US$ 60,96 de quem ficou |
| Contrato | Mensal: 42,7% de churn, anual: 11,5%, dois anos: 3,3%. O mensal reúne 88,0% dos cancelados e 86,4% da fatura perdida |
| Internet | Fibra óptica: 42,0%, DSL: 19,4%, sem internet: 7,2%. A fibra responde por 82,1% da fatura perdida |
| Pagamento | Cheque eletrônico: 45,1%, contra 15,6% a 19,4% nas demais formas |
| Tempo de permanência | 61,6% de churn no primeiro mês, caindo para 9,5% depois de 48 meses |
| Preço da parcela | A faixa de US$ 70 a 90 tem o maior churn (37,7%). A renda não explica o cancelamento (US$ 5.168 de quem cancelou contra US$ 5.082 de quem ficou) |
| Combinação mais crítica | Contrato mensal, fibra óptica e cheque eletrônico: 59,9% de churn em 1.038 clientes, com US$ 54.088 perdidos por mês (US$ 649.059 por ano) |

As 8 combinações mais críticas reúnem 47,7% dos clientes, mas 84% de todos os cancelamentos.

## Arquitetura dos dados

O notebook segue a arquitetura em camadas (medalhão):

| Camada | O que faz |
|---|---|
| **Bronze** | Leitura do `history.csv` (5.634 linhas e 23 colunas) e diagnóstico inicial: valores únicos, nulos, duplicados e tipos |
| **Silver** | Limpeza e tipagem da base: padronização de `PhoneService` (yes/no), tratamento de `tenure` com valor `unknown` (recuperado por `TotalCharges ÷ MonthlyCharges` e limitado a 72 meses), estimativa dos `TotalCharges` nulos (`tenure × MonthlyCharges`), remoção de 1 linha sem como recuperar `tenure` e `TotalCharges`, conversão para texto, categórico, booleano, inteiro e decimal |
| **Gold** | Cada gráfico é uma visão Gold: a Silver é filtrada e agregada para responder a uma pergunta de negócio, já pronta para leitura (taxa de churn, número de clientes ou fatura perdida) |

Resultado da limpeza: 5.634 linhas na Bronze e 5.633 na Silver, sem linhas duplicadas, com 18 valores de `tenure` e 277 de `TotalCharges` estimados.

## Dicionário de dados

| Coluna | Descrição | Tipo |
|---|---|---|
| `customerID` | Identificador único do cliente | String |
| `gender` | Gênero (`Male`, `Female`) | Categórico |
| `SeniorCitizen` | Indica se o cliente é idoso | Booleano |
| `Partner` | Possui parceiro(a) | Booleano |
| `Dependents` | Possui dependentes | Booleano |
| `tenure` | Tempo de relacionamento, em meses | Inteiro |
| `PhoneService` | Possui serviço de telefonia | Booleano |
| `MultipleLines` | Possui mais de uma linha (`Yes`, `No`, `No phone service`) | Categórico |
| `InternetService` | Tipo de internet (`DSL`, `Fiber optic`, `No`) | Categórico |
| `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport` | Serviços adicionais (`Yes`, `No`, `No internet service`) | Categórico |
| `StreamingTV`, `StreamingMovies` | Serviços de streaming (`Yes`, `No`, `No internet service`) | Categórico |
| `Contract` | Tipo de contrato (`Month-to-month`, `One year`, `Two year`) | Categórico |
| `PaperlessBilling` | Fatura digital | Booleano |
| `PaymentMethod` | Forma de pagamento (`Electronic check`, `Mailed check`, `Bank transfer (automatic)`, `Credit card (automatic)`) | Categórico |
| `MonthlyCharges` | Valor cobrado por mês | Decimal |
| `TotalCharges` | Valor total cobrado no período de relacionamento | Decimal |
| `Churn` | Indica se o cliente cancelou | Booleano |
| `CustomerFeedback` | Feedback do cliente, em texto livre | String |
| `MonthlyIncome` | Renda mensal do cliente | Decimal |

## Estrutura do repositório

```
.
├── PII2_G[X]_[Nome].ipynb   # notebook completo: Bronze, Silver, Gold, análises e conclusões
├── history.csv              # base de dados utilizada
└── README.md
```

O notebook está organizado em seções:

1. Bronze: leitura e diagnóstico
2. Silver: limpeza, tratamento e tipagem
3. Perguntas de negócio e Gold (visualizações e indicadores), com 8 blocos de análise:
   1. Visão geral: clientes, faturamento mensal e parcela média
   2. Tipo de contrato
   3. Serviço de internet
   4. Forma de pagamento
   5. Tempo de relacionamento
   6. Preço da parcela e renda
   7. Combinações de contrato, internet e pagamento (maior churn e maior perda)
   8. Sentimento e motivos de cancelamento (VADER)
4. Conclusões e recomendações

## Como executar

**Pré-requisitos:** Python 3.9 ou superior e Jupyter (Notebook ou Lab).

1. Clone o repositório e entre na pasta:

   ```bash
   git clone https://github.com/VictorLapaDev/PII2_databricks.git
   cd PII2_databricks
   ```

2. Instale as dependências:

   ```bash
   pip install pandas numpy matplotlib plotly vaderSentiment jupyter
   ```

3. Abra o notebook e execute todas as células (**Kernel → Restart & Run All**). O arquivo `history.csv` precisa estar na mesma pasta do notebook:

   ```bash
   jupyter notebook
   ```

## Conclusões e recomendações

- **Foco nos primeiros meses (onboarding):** o risco de cancelamento é maior no início da relação. Recomenda-se acompanhamento ativo nos primeiros meses de contrato.
- **Migração de contrato e meio de pagamento:** o perfil de maior risco combina contrato mensal, fibra óptica e cheque eletrônico. Incentivar planos anuais e débito automático ou cartão, com pequenos descontos ou benefícios, ataca a maior fonte de perda de receita.
- **Revisão competitiva da fibra óptica:** a fibra concentra 82,1% da fatura perdida e cancela 42,0% dos seus clientes, o que sugere revisar o custo-benefício e a estabilidade técnica do produto.

## Limitações

- As relações encontradas são associações e não provam causa.
- A projeção anual de perda assume que os clientes que cancelaram teriam permanecido por 12 meses.
- Parte dos dados foi estimada na camada Silver (18 valores de `tenure` e 277 de `TotalCharges`) e 1 linha foi removida.
- A renda (`MonthlyIncome`) não mostrou relação com o churn.
- A análise de sentimento (VADER) foi aplicada aos feedbacks de clientes que cancelaram, escritos em inglês, e serve para entender motivos, não para prever cancelamentos.

## Autoria

- Victor Lapa, Luiz Henrique, Guilherme Vilanova, Grupo [1]