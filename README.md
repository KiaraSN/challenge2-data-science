# 📊 Telecom X - Análise de Evasão de Clientes (Churn)

## 📌 Sobre o Projeto

Foi desenvolvido com o objetivo de analisar o problema de **evasão de clientes (Churn)** em uma empresa de telecomunicações.

A empresa vem enfrentando um alto índice de cancelamentos e precisa entender **quais fatores influenciam a saída dos clientes**, para que estratégias de retenção possam ser desenvolvidas.

Neste projeto foi realizado o processo completo de **ETL (Extract, Transform, Load)** utilizando **Python**, seguido de uma **Análise Exploratória de Dados (EDA)** para identificar padrões e possíveis causas da evasão.

---

# 🎯 Objetivo

O objetivo da análise é:

- Extrair dados de uma API
- Realizar limpeza e transformação dos dados
- Estruturar os dados para análise
- Identificar padrões relacionados ao churn
- Gerar insights que possam ajudar a reduzir a evasão de clientes

---

# 🛠️ Tecnologias Utilizadas

- **Python**
- **Pandas** → Manipulação de dados
- **Matplotlib** → Visualização de dados
- **Seaborn** → Gráficos estatísticos
- **Requests** → Extração de dados da API
- **Jupyter Notebook**

---

# 🔄 Processo de ETL

## 📌 Extração

Os dados foram extraídos de uma API hospedada no GitHub no formato **JSON**.

Fonte dos dados:

https://github.com/alura-cursos/challenge2-data-science/blob/main/TelecomX_Data.json

A extração foi realizada utilizando a biblioteca `requests`, convertendo os dados para um **DataFrame do Pandas** para facilitar a manipulação.

---

## 🔧 Transformação

Durante a etapa de transformação foram realizadas diversas operações de limpeza e preparação dos dados:

- Remoção de registros duplicados
- Tratamento de valores nulos
- Conversão de colunas numéricas armazenadas como texto
- Padronização dos nomes das colunas
- Conversão de variáveis categóricas
- Verificação de inconsistências nos dados

Essa etapa é essencial para garantir que os dados estejam **confiáveis e prontos para análise**.

---

## 📊 Carga e Análise Exploratória

Após a limpeza, os dados foram organizados para permitir análises exploratórias.

Foram criadas visualizações para identificar padrões como:

- Distribuição de churn
- Churn por tipo de contrato
- Relação entre tempo de permanência e evasão
- Correlação entre variáveis numéricas

Essas análises ajudam a compreender o comportamento dos clientes.

---

# 📈 Principais Análises

## Distribuição de Churn

A análise mostrou que uma parcela significativa dos clientes cancelou o serviço.

Isso indica que a empresa possui um **problema relevante de retenção**.

---

## Tipo de Contrato

Clientes com **contrato mensal** apresentam maior probabilidade de evasão.

Já clientes com **contratos mais longos** tendem a permanecer mais tempo na empresa.

---

## Tempo de Permanência

Clientes que permanecem por **menos tempo na empresa** possuem maior chance de cancelar o serviço.

Isso pode indicar problemas no **processo inicial de fidelização**.

---

## Correlação entre Variáveis

A análise de correlação permite identificar relações entre variáveis financeiras e comportamentais dos clientes.

Essas relações podem ser exploradas futuramente em **modelos preditivos de churn**.

---

# 💡 Insights Obtidos

Com base nas análises realizadas, alguns pontos importantes foram identificados:

- Clientes com **contratos mensais** apresentam maior taxa de cancelamento
- Clientes com **pouco tempo de permanência** possuem maior probabilidade de churn
- Alguns padrões financeiros podem estar relacionados ao cancelamento

Esses fatores indicam possíveis oportunidades de melhoria na retenção de clientes.

---

# 🚀 Sugestões para Redução de Churn

Com base nos resultados da análise, algumas estratégias podem ser consideradas:

- Criar **benefícios para contratos de longo prazo**
- Desenvolver **programas de retenção para novos clientes**
- Monitorar clientes com **alto risco de churn**
- Implementar **modelos preditivos de evasão**

Essas ações podem ajudar a empresa a reduzir a taxa de cancelamento e melhorar a fidelização dos clientes.

---

# 📚 Aprendizados

Durante o desenvolvimento deste projeto foram aplicados conhecimentos importantes da área de **Data Science**, incluindo:

- Processo de **ETL**
- Limpeza e tratamento de dados
- Análise exploratória de dados (EDA)
- Visualização de dados
- Identificação de padrões e geração de insights

---

# 👩‍💻 Autora
Feito por [Kiara (Suellen B.)]

Projeto desenvolvido como parte do desafio de **Data Science da Alura**.

