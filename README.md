# 🌾 Semeando o Sucesso: Previsão de Culturas Agrícolas com Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification-success?style=for-the-badge)

<div align="center">
  <img width="1376" height="768" alt="Capa do Projeto Semeando o Sucesso" src="https://github.com/user-attachments/assets/fe9b67f2-e5c4-4c32-b2bb-cfa157a8c66d" />
</div>

<div align="center">
  <br />
  <a href="https://sites.google.com/view/dashboard-semeando-o-sucesso-c/full-page-embed?authuser=1">
    <img src="https://img.shields.io/badge/📊_ACESSAR_DASHBOARD_INTERATIVO-2ea44f?style=for-the-badge" alt="Dashboard Interativo" />
  </a>
</div>

---

## 📑 Contexto & Estudo de Caso

<p align="center">
  <img width="530" height="354" alt="Estudo de Caso" src="https://github.com/user-attachments/assets/038008dd-04d9-48a0-acc3-2e3ffbd31174" />
</p>

Medir métricas essenciais do solo — como **Nitrogênio (N)**, **Fósforo (P)**, **Potássio (K)** e **pH** — é fundamental para maximizar a produtividade agrícola. No entanto, como essas análises podem ser caras e demoradas, agricultores frequentemente precisam priorizar quais parâmetros medir conforme o orçamento disponível.

### 🎯 Objetivo
Construir modelos de **classificação multiclasse** utilizando Regressão Logística para:
1. Prever a cultura ideal (`crop`) entre **22 opções diferentes** com base nas características químicas do solo.
2. Identificar qual **única característica** possui o maior poder preditivo isolado para ajudar o agricultor a priorizar investimentos.

---

## 📊 Sobre o Dataset (`soil_measures.csv`)

O conjunto de dados é perfeitamente balanceado e não possui valores ausentes, contendo **2.200 registros** (100 amostras para cada uma das 22 culturas)[cite: 2]:

| Coluna | Tipo | Descrição |
| :--- | :---: | :--- |
| **`N`** | `int64` | Proporção de Nitrogênio no solo |
| **`P`** | `int64` | Proporção de Fósforo no solo |
| **`K`** | `int64` | Proporção de Potássio no solo |
| **`ph`** | `float64` | Valor de pH do solo |
| **`crop`** *(Target)* | `object` | Cultura recomendada (22 classes distintas, ex.: `rice`, `maize`, `coffee`, `apple`, etc.)[cite: 2] |

<details>
<summary><b>👀 Ver imagens da importação e exploração dos dados</b></summary>
<br />
<img width="870" height="646" alt="Importação dos dados" src="https://github.com/user-attachments/assets/9c4f4758-2980-4bb4-9c2b-2b946bb83d8c" />
<img width="885" height="642" alt="Inspeção dos dados" src="https://github.com/user-attachments/assets/0580d07e-3b33-435b-8abf-1048ff88a9fa" />
</details>

---

## 🔍 Metodologia & Resultados

Os dados foram divididos em **80% para treino** e **20% para teste** (`random_state=42`)[cite: 2]. Foi treinada uma **Regressão Logística Multinomial** (`f1_score` ponderado) avaliando cada característica isoladamente e, posteriormente, o conjunto completo padronizado[cite: 2].

### Comparativo de Desempenho (F1-Score)

| Modelo / Feature | F1-Score (`weighted`) | Desempenho Relativo |
| :--- | :---: | :--- |
| **Todas as Features Padronizadas (N + P + K + pH)** | **`0.6475`** | 🏆 Melhor cenário geral |
| **Potássio (`K`)** *(isolada)* | **`0.2390`** | 🥇 Melhor feature individual[cite: 2] |
| **Fósforo (`P`)** *(isolada)* | `0.1476` | 🥈 2ª melhor feature individual[cite: 2] |
| **Nitrogênio (`N`)** *(isolada)* | `0.0915` | 🥉 3ª melhor feature individual[cite: 2] |
| **pH (`ph`)** *(isolada)* | `0.0458` | Menor poder preditivo isolado[cite: 2] |

<img width="728" height="660" alt="Código Análise Individual" src="https://github.com/user-attachments/assets/546490cc-cb17-4a3c-84b6-cd8f99222a5d" />
<img width="840" height="257" alt="Resultado Análise Individual" src="https://github.com/user-attachments/assets/4977a1b9-b88e-4ae6-b9cd-4b5098ef9249" />

### 📏 Impacto da Padronização e Uso Conjunto

<img width="840" height="637" alt="Código Características Padronizadas" src="https://github.com/user-attachments/assets/3a4c7b04-dd51-4450-ab5f-05e0b349e313" />
<img width="1100" height="701" alt="Resultado Características Padronizadas" src="https://github.com/user-attachments/assets/b6d85934-0ee1-4ad2-b05e-7f857cd1d819" />

---

## 🌱 Matriz de Correlação entre Nutrientes

<img width="688" height="243" alt="Código Correlação" src="https://github.com/user-attachments/assets/4b634fdf-9257-4e3e-acb6-62e63bd0ecdf" />
<img width="637" height="528" alt="Heatmap de Correlação" src="https://github.com/user-attachments/assets/4523a2aa-9978-4545-870a-cc8e27ec85d7" />

**Principais insights do heatmap:**
* **Forte correlação positiva (`0.74`) entre Fósforo (P) e Potássio (K):** em solos com alto nível de Fósforo, o Potássio tende a ser elevado na mesma direção.
* **Independência do Nitrogênio (N) e pH:** ambos apresentam correlações lineares fracas com os demais nutrientes (`-0.23` entre N e P; `-0.14` entre N e K; `0.10` entre N e pH; `-0.14` entre pH e P; `-0.17` entre pH e K).

---

## 🧪 Análise Visual Comparativa (N, P e K)

<img width="1053" height="281" alt="Código Comparativo NPK" src="https://github.com/user-attachments/assets/d583c39c-6bdc-442f-b953-dcd6b72f5bc5" />
<img width="1280" height="641" alt="Gráfico Comparativo 1" src="https://github.com/user-attachments/assets/2bcce139-5cc2-4cde-b47d-8ef4899210c8" />
<img width="790" height="490" alt="Gráfico Comparativo 2" src="https://github.com/user-attachments/assets/bc6d84cd-8de1-4f5d-a843-ceac1989a6fa" />

---

## 💡 Conclusão & Recomendação Prática

* **Se o orçamento for restrito (apenas 1 medição):** priorize o **Potássio (`K`)**, que alcançou o maior F1-Score individual (**`0.2390`**), superando Fósforo (`0.1476`), Nitrogênio (`0.0915`) e pH (`0.0458`)[cite: 2].
* **Cenário ideal para máxima assertividade:** a análise conjunta e padronizada de todos os parâmetros (**N, P, K e pH**) eleva o F1-Score para **`0.6475`** — um salto de mais de **2,7x** em relação à melhor métrica isolada — oferecendo uma recomendação muito mais confiável para a safra.

---

## 👨‍💻 Autor

**Igor Costa Pinheiro**  
Pós-graduando em Data Science — UNICAMP | Analista de Dados  
* 🔗 [GitHub](https://github.com/Igorpinheiro7)
