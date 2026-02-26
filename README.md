# Challenge Telecom X 2

# 📊 Análise e Predição de Evasão de Clientes (Churn) — Telecom X2

## 📌 Sobre o Projeto

Este projeto tem como objetivo analisar e prever a evasão de clientes (Churn) da empresa Telecom X utilizando técnicas de análise exploratória de dados e Machine Learning.

A proposta é identificar os principais fatores que influenciam o cancelamento de serviços e desenvolver modelos preditivos capazes de antecipar quais clientes possuem maior probabilidade de evasão.

---

## 🎯 Objetivos

* Entender o perfil dos clientes que cancelam o serviço
* Identificar variáveis mais associadas ao churn
* Construir modelos preditivos para antecipar evasão
* Analisar a importância das variáveis nos modelos
* Gerar insights estratégicos para retenção de clientes

---

## 🛠 Tecnologias Utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Requests
* Google Colab / Jupyter Notebook

---

## 📂 Estrutura do Projeto

<pre class="overflow-visible! px-0!" data-start="1145" data-end="1217"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>📁 Challenge-Telecom-X</span><br/><br/><span>│</span><br/><span>├── 📓 notebook.ipynb</span><br/><span>└── 📄 README.md</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>

---

# 🔄 Etapas do Projeto

## 1️⃣ Extração

* Importação dos dados via API (formato JSON)
* Normalização da estrutura aninhada
* Conversão para DataFrame

---

## 2️⃣ Transformação

* Remoção de colunas irrelevantes
* Tratamento de valores ausentes
* Conversão de variáveis categóricas
* Aplicação de One-Hot Encoding
* Criação da variável alvo (Churn binário)
* Análise da proporção de evasão

---

## 3️⃣ Análise Exploratória

* Distribuição do churn
* Análise de churn por tipo de contrato
* Análise por método de pagamento
* Comparação entre variáveis numéricas
* Correlação entre variáveis
* Identificação preliminar de fatores de risco

---

## 4️⃣ Modelagem Preditiva

### 🔹 Regressão Logística

* Aplicação de normalização (StandardScaler)
* Treinamento do modelo
* Avaliação com:
  * Acurácia
  * Precisão
  * Recall
  * F1-score
  * Matriz de confusão

### 🔹 Random Forest

* Treinamento sem necessidade de normalização
* Avaliação com as mesmas métricas
* Comparação de desempenho com a Regressão Logística

---

## 📊 Análise de Importância das Variáveis

### 🔎 Regressão Logística

* Análise dos coeficientes
* Identificação de variáveis com maior impacto positivo e negativo na evasão

### 🌳 Random Forest

* Uso de `feature_importances_`
* Identificação das variáveis que mais contribuem para a redução da impureza nas árvores

---

# 📈 Principais Resultados

* Clientes com contrato **Month-to-month** apresentam maior probabilidade de churn
* Clientes com menor tempo de permanência possuem maior risco de evasão
* Cobranças mensais mais altas aumentam a chance de cancelamento
* O tipo de serviço de internet influencia diretamente na evasão

A Random Forest apresentou melhor desempenho geral, enquanto a Regressão Logística ofereceu maior interpretabilidade.

---

# 🔍 Principais Insights

* Tempo de contrato é um dos fatores mais críticos
* Contratos mensais representam o maior risco
* Clientes novos são mais vulneráveis à evasão
* O valor da mensalidade impacta diretamente na retenção

---

# 💡 Estratégias de Retenção

* Incentivar contratos anuais ou bianuais
* Criar programas de fidelização nos primeiros meses
* Oferecer descontos progressivos por tempo de permanência
* Monitorar clientes com mensalidades elevadas
* Desenvolver campanhas específicas para clientes de maior risco

---

# 🚀 Como Executar o Projeto

1. Clone este repositório
2. Abra o notebook no Google Colab
3. Execute as células na ordem apresentada
4. Analise os resultados e métricas geradas

---

# 📌 Conclusão

O projeto demonstrou que é possível prever a evasão de clientes com bom desempenho utilizando técnicas de Machine Learning.

Além da capacidade preditiva, a análise permitiu identificar fatores estratégicos que podem orientar decisões empresariais voltadas à retenção de clientes.

---

## 📬 Contato

Projeto desenvolvido para fins acadêmicos e aprendizado em análise de dados e Machine Learning.

---

⭐ Se curtiu o projeto, deixa uma estrela no repositório!
