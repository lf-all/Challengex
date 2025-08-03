# 📊 Análise de Evasão de Clientes (Churn) – TelecomX

Este projeto tem como foco analisar os fatores que contribuem para a **evasão de clientes (churn)** na empresa fictícia **TelecomX**, com base em dados reais disponibilizados em JSON. A análise abrange o processo completo de importação, tratamento, visualização e extração de insights que podem orientar decisões estratégicas para retenção de clientes.

---

## 🧭 Introdução

No setor de telecomunicações, manter os clientes ativos é fundamental para garantir estabilidade financeira e competitividade. A evasão — ou **churn** — representa uma perda de receita e eleva os custos operacionais, exigindo ações preventivas por parte das empresas. Este estudo visa compreender o comportamento dos clientes da TelecomX, identificar os principais fatores associados à saída de usuários e sugerir ações práticas para minimizar esse movimento.

---

## 🧼 Limpeza e Tratamento de Dados

O conjunto de dados foi extraído de um arquivo JSON estruturado em blocos aninhados (`customer`, `phone`, `internet`, `account`). As etapas realizadas incluíram:

- **Normalização** das colunas aninhadas para um formato tabular único.
- **Remoção de inconsistências**, como espaços em branco em colunas numéricas.
- Conversão da coluna `Charges.Total` para tipo `float`.
- Criação da variável `Contas_Diarias`, que calcula o custo médio diário com base no valor mensal.
- Transformação de variáveis categóricas em **variáveis binárias** (0 e 1) para análise quantitativa.

---

## 📊 Análise Exploratória de Dados (EDA)

A análise visual explorou a relação entre o churn e diversas variáveis:

- **Distribuição Geral de Evasão:** 27% dos clientes abandonaram o serviço.
- **Perfil Pessoal:**
  - Gênero apresentou pouca influência no churn.
  - Clientes **idosos**, **sem parceiro** ou **sem dependentes** mostraram maior propensão à saída.
- **Tipo de Contrato:** A maioria dos cancelamentos veio de contratos **mensais**. Planos de um ou dois anos apresentaram retenção maior.
- **Método de Pagamento:** Clientes que utilizavam **cheque eletrônico** registraram mais evasões; os que usavam **pagamento automático** mostraram maior permanência.
- **Fatura Digital:** A cobrança via **fatura sem papel** esteve associada à evasão mais alta.
- **Serviços Contratados:** 
  - Clientes que **não utilizavam serviços adicionais** como segurança online, backup e suporte técnico demonstraram maior propensão ao churn.
  - Serviços de **streaming** também revelaram um vínculo com menor retenção.
- **Tipo de Internet:** Clientes com **fibra óptica** tiveram taxa de churn mais elevada, possivelmente por conta do perfil do usuário ou do custo.
- **Cobranças Financeiras:** Clientes que cancelaram tinham, em média, **valores mensais mais altos** mas acumularam **menos valor total**, indicando cancelamento precoce.

---

## 📌 Conclusões e Insights

A análise permitiu traçar o perfil mais comum entre os clientes que saem da empresa:

- Contrato mensal.
- Pagamento manual (cheque eletrônico).
- Pouco uso de serviços adicionais.
- Ausência de dependentes ou parceiros.
- Desistência logo nos primeiros meses do contrato.

Esses padrões revelam que o churn está concentrado em clientes com menor engajamento e vínculos mais frágeis com a empresa. Ao identificar esses sinais precoces, a empresa pode **antecipar ações de retenção** e reduzir significativamente a evasão.

---

## ✅ Recomendações

Com base nas descobertas, são sugeridas as seguintes estratégias para a TelecomX:

- **Incentivar contratos de longo prazo**, com ofertas de desconto ou bônus.
- **Aumentar o engajamento** nos primeiros meses de uso, por meio de comunicação ativa e tutoriais sobre os serviços contratados.
- **Oferecer pacotes de serviços adicionais** como suporte técnico e segurança online como cortesia inicial.
- **Estimular o uso de pagamentos automáticos**, com benefícios para quem migrar de cheque eletrônico.
- **Criar um sistema de alerta de churn**, baseado em perfis identificados, permitindo ações proativas de retenção.
- **Investir em uma experiência mais clara e positiva na cobrança digital**, para reduzir insatisfação.

---

## 📂 Estrutura do Projeto

📁 projeto_churn_telecomx/
├── churn_telecomx_analysis.ipynb # Notebook com a análise completa
├── README.md # Este arquivo
├── relatorio_final.md / .pdf # Relatório textual detalhado
├── requirements.txt # Dependências do projeto
└── imagens/ # Imagens geradas (opcional)


---

## 🛠️ Tecnologias e Bibliotecas Utilizadas

- **Python 3.10+**
- [pandas](https://pandas.pydata.org/)
- [numpy](https://numpy.org/)
- [matplotlib](https://matplotlib.org/)
- [seaborn](https://seaborn.pydata.org/)
- [plotly](https://plotly.com/python/)

---
## 📈 Exemplos de Visualizações
As principais visualizações geradas incluem:

Gráficos de barras com distribuição de churn por contrato, pagamento e uso de serviços.

Histogramas comparando média de cobranças entre clientes ativos e inativos.

Gráficos com separação de perfis por idade, gênero e dependentes.

Análises comparativas de serviços extras (streaming, backup, segurança online).

Distribuições temporais de churn por tempo de contrato.
## 

Análises comparativas de serviços extras (streaming, backup, segurança online).

Distribuições temporais de churn por tempo de contrato.
## 

👤 Autor
lf.all
