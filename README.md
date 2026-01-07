# 📊 Análise de Inadimplência com Modelagem Preditiva

Projeto de **Data Science aplicado à gestão de risco de crédito**, combinando **Análise Exploratória de Dados (EDA)**, **engenharia de variáveis** e **modelagem preditiva** para identificar padrões de inadimplência e apoiar decisões estratégicas de concessão e gestão de crédito.

---

## 🎯 Objetivo do Projeto

O objetivo deste projeto é **prever a inadimplência de clientes de crédito** e, principalmente, **traduzir os resultados analíticos em insights acionáveis para o negócio**, permitindo:

- Redução de perdas financeiras
- Melhoria na concessão de crédito
- Segmentação inteligente da carteira
- Apoio à tomada de decisão baseada em dados

---

## 🧠 Abordagem Analítica

O projeto foi estruturado seguindo um fluxo profissional de análise de risco:

1. **Entendimento do problema e do dataset**
2. **Limpeza e preparação dos dados**
3. **Análise exploratória focada em risco**
4. **Análise temporal e comportamental**
5. **Modelagem preditiva**
6. **Síntese executiva e recomendações de negócio**

---

## 📂 Estrutura do Projeto

📁 projeto_an_inadimplencia
│
├── 01_contexto_risco.ipynb
├── 02_limpeza_preparacao.ipynb
├── 03_analise_exploratoria.ipynb
├── 04_analise_temporal.ipynb
├── 05_padroes_risco.ipynb
├── 06_modelagem_preditiva.ipynb
├── 07_sintese_executiva.ipynb
│
├── 📁 data
│ └── dataset_credito.csv
│
├── 📁 outputs
│ ├── graficos/
│ └── Analise_Inadimplencia_Modelagem_Preditiva.pdf
│
└── README.md

---

## 📊 Principais Análises Realizadas

Durante o projeto, foram construídas análises e visualizações como:

- Distribuição de inadimplência
- Atraso de pagamento vs inadimplência
- Limite de crédito por status
- Faturas médias por perfil de risco
- Distribuição etária por inadimplência
- Mapa de correlação das variáveis
- Importância das variáveis
- Comparação de modelos (AUC)
- Curva ROC
- Matriz de confusão

Essas análises permitiram identificar **padrões claros de comportamento financeiro associados ao risco de default**.

---

## 🤖 Modelagem Preditiva

Foram avaliados diferentes modelos de classificação, incluindo:

- Regressão Logística
- Árvore de Decisão
- Random Forest
- Gradient Boosting

### Métrica principal:

- **ROC AUC**, adequada para problemas de classes desbalanceadas

### Destaques:

- Modelos ensemble apresentaram melhor performance preditiva
- A Regressão Logística se destacou pela interpretabilidade
- As variáveis mais relevantes estão ligadas a **histórico de atrasos e comportamento de pagamento**

---

## 📈 Principais Insights de Negócio

- A inadimplência está fortemente associada ao **comportamento financeiro**, não a fatores demográficos isolados
- Atrasos recentes são indicadores críticos de risco
- Uso elevado do limite e faturas crescentes aumentam significativamente a probabilidade de default
- É possível antecipar risco e agir preventivamente com alto grau de precisão

---

## 💼 Recomendações Estratégicas

Com base nos resultados obtidos, o projeto sugere:

- Implementação de **alertas de risco antecipado**
- Ajuste dinâmico de limites de crédito
- Segmentação da carteira por probabilidade de inadimplência
- Estratégias diferenciadas de cobrança e retenção
- Apoio à concessão de crédito baseada em modelos preditivos explicáveis

---

## 🏁 Conclusão

Este projeto demonstra como **Data Science pode ser aplicada de forma prática e estratégica na gestão de risco de crédito**, indo além da modelagem técnica e entregando **valor real para o negócio**.

A abordagem apresentada é escalável, adaptável e aplicável tanto em bancos tradicionais quanto em fintechs e operações de crédito digital.

---

## 📬 Contato

Caso este projeto desperte interesse para aplicações reais, discussões técnicas ou oportunidades profissionais, fico à disposição para aprofundar como essa abordagem pode ser adaptada às necessidades do seu negócio.

🔗 **LinkedIn:**  
https://www.linkedin.com/in/sir-bitencourt-datascience/

💻 **GitHub:**  
https://github.com/Sir-Bitencourt

🌐 **Portfólio:**  
https://portfolio-ds-two-pearl.vercel.app/

---
