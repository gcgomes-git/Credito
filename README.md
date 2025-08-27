# 📊 Modelo de Machine Learning para Liberação de Crédito

Este projeto tem como objetivo criar um **modelo preditivo** para avaliar se um cliente deve ou não ter um crédito liberado, com base em informações pessoais, financeiras e histórico.  
Além do modelo, foi criada uma **interface interativa no Google Colab** para simular o preenchimento de dados de novos clientes e prever a probabilidade de aprovação de crédito.

---

## 🧠 Tecnologias Utilizadas
- Python 3.x  
- Pandas, Numpy  
- Matplotlib, Seaborn  
- Scikit-learn (Random Forest, GridSearchCV, Preprocessing)  
- Ipywidgets (para interface interativa)  
- Google Colab  

---

## 🔎 Etapas do Projeto

### 1. Análise Exploratória dos Dados
- Verificação de **valores nulos** e estatísticas descritivas.  
- Detecção de **outliers** com boxplots.  
- Visualização de distribuições de variáveis categóricas.  

---

### 2. Pré-Processamento
- Remoção de colunas irrelevantes (`CODIGO_CLIENTE`).  
- Codificação de variáveis categóricas com **LabelEncoder**.  
- Normalização de variáveis numéricas com **MinMaxScaler**.  

---

### 3. Construção do Modelo
- Divisão em **treino (70%)** e **teste (30%)**.  
- Criação de modelo com **RandomForestClassifier**.  
- Otimização de hiperparâmetros com **GridSearchCV**.  

---

### 4. Avaliação do Modelo
- Acurácia em treino e teste.  
- Tempo de treinamento.  
- Identificação das variáveis mais relevantes para aprovação de crédito.  

---

### 5. Interface Interativa no Google Colab
Criada com **ipywidgets**, permite inserir dados de um cliente e obter:  
- Previsão: **Aprovado ❇️** ou **Reprovado ❌**  
- Probabilidade de aprovação/reprovação
