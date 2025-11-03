# Projeto de Clusterização de Países

Projeto desenvolvido em Python para agrupar países com base em **indicadores socioeconômicos e de saúde**, utilizando técnicas de **aprendizado não supervisionado**.

Base de dados original:  
[Kaggle - Unsupervised Learning on Country Data](https://www.kaggle.com/datasets/rohan0301/unsupervised-learning-on-country-data)

---

## 📘 Estrutura do Projeto

| Etapa | Descrição |
|-------|------------|
| **1️⃣ Infraestrutura** | Criação de ambiente virtual, instalação das bibliotecas e geração do `requirements.txt`. |
| **2️⃣ Leitura e EDA** | Exploração da base (`Country-data.csv`): tipos de dados, distribuições, outliers e correlações. |
| **3️⃣ Pré-processamento** | Detecção de outliers via Z-Score e padronização com `StandardScaler`. |
| **4️⃣ Clusterização** | Aplicação dos algoritmos **K-Means**, **Hierárquico (Ward)** e **K-Means com Medóide**. |
| **5️⃣ Discussão** | Comparação dos métodos, análise de sensibilidade a outliers e explicação sobre DBSCAN. |

---

## ⚙️ Tecnologias Utilizadas

- **Python 3.12.4**  
- **Jupyter Notebook**
- Bibliotecas principais:
  - `pandas`, `numpy`, `matplotlib`, `seaborn`
  - `scikit-learn`, `scipy`, `plotly`

---

## 📈 Resultados Principais

- **Número de países:** 167  
- **K-Means (k=3)**: Silhouette Score = **0.2833**  
- **Clusters obtidos:**
  - **Cluster 0** – Países desenvolvidos (ex: Islândia, Suécia)  
  - **Cluster 1** – Países menos desenvolvidos (ex: Guiné, Gana)  
  - **Cluster 2** – Países emergentes (ex: Tunísia, Jamaica)  
- **K-Means com Medóide:** convergiu em 3 iterações, ARI = 0.7014  
- **Hierárquico vs K-Means:** ARI = 0.5370  

---

## 📂 Arquivos no Repositório
Projeto_Clusterizacao/
├── Projeto_Clusterizacao.ipynb # Notebook principal
├── Country-data.csv # Base de dados original
├── data-dictionary.csv # Dicionário de variáveis
├── requirements.txt # Lista de dependências
└── README.md # Este arquivo

## 👨‍💻 Autor
**Gustavo Barcelos Foligno**  