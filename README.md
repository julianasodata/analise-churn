# Análise de Churn - Customer Churn Prediction – Telecom

# 📉 Customer Churn Prediction – Telecom

## 📌 Visão Geral
Este projeto tem como objetivo analisar e prever o **cancelamento de clientes (churn)** em uma empresa de telecomunicações utilizando técnicas de **Ciência de Dados e Machine Learning**.

A partir do dataset **Telco Customer Churn (Kaggle)**, foram explorados os principais fatores que influenciam a saída de clientes e desenvolvidos modelos de classificação para identificar clientes com maior risco de churn.

O projeto foi desenvolvido no **Google Colab** utilizando **Python**, com foco em análise exploratória, pré-processamento de dados, modelagem preditiva e geração de insights acionáveis para o negócio.

---

## 🎯 Objetivos do Projeto
- Identificar padrões e variáveis associadas ao churn de clientes  
- Realizar análise exploratória dos dados (EDA)  
- Preparar os dados para modelagem (limpeza e feature engineering)  
- Treinar e comparar diferentes modelos de classificação  
- Avaliar o desempenho dos modelos com métricas adequadas  
- Gerar insights que possam apoiar estratégias de **retenção de clientes**

---

## 🗂️ Dataset
- **Fonte:** Kaggle – Telco Customer Churn  
- **Registros:** Clientes de uma empresa de telecomunicações  
- **Variável alvo:** `Churn`  
  - `1` → Cliente cancelou  
  - `0` → Cliente ativo  

### Principais variáveis:
- Dados demográficos (gênero, idade, dependentes)
- Informações contratuais (tipo de contrato, tempo de permanência)
- Serviços contratados (internet, streaming, suporte técnico)
- Informações financeiras (cobrança mensal e total)

---

## 🧪 Metodologia

### 1️⃣ Análise Exploratória (EDA)
- Avaliação da distribuição do churn
- Análise de variáveis categóricas e numéricas
- Identificação de padrões relacionados ao cancelamento

### 2️⃣ Limpeza e Pré-processamento
- Tratamento de valores ausentes
- Conversão de tipos de dados
- Codificação de variáveis categóricas
- Normalização de variáveis numéricas

### 3️⃣ Modelagem
Foram testados diferentes algoritmos de classificação:
- Regressão Logística  
- Árvore de Decisão  
- Random Forest  

### 4️⃣ Avaliação
Os modelos foram avaliados utilizando:
- Accuracy  
- Precision  
- Recall  
- F1-score  

Também foi realizada a comparação entre os modelos para identificar o melhor desempenho.

---

## 📊 Resultados e Insights
- Clientes com **contratos mensais** apresentaram maior taxa de churn  
- Tempo de permanência (**tenure**) é um forte indicador de cancelamento  
- Serviços adicionais como **suporte técnico** e **segurança online** estão associados a menor churn  
- Modelos baseados em árvores apresentaram melhor desempenho em capturar relações não lineares  

Esses insights podem ser utilizados para criar estratégias de retenção mais eficazes e personalizadas.

---

## ▶️ Como Executar o Projeto
1. Faça o download do arquivo `.ipynb`
2. Abra no **Google Colab** ou **Jupyter Notebook**
3. Execute as células na ordem apresentada

---

## 🛠 Tecnologias Utilizadas
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## 👩‍💻 Autora
**Juliana Santos**  
Projeto desenvolvido para fins de estudo e construção de portfólio em **Ciência de Dados**.

---

## ⭐ Observação
Este projeto faz parte da minha jornada de aprendizado em **Ciência de Dados**, com foco em análise preditiva e aplicações reais de negócio.


