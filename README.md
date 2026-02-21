# 🔮 CEAPS Forecasting — Previsão de Gastos do Senado Federal com Machine Learning

Projeto de forecasting dos gastos dos senadores brasileiros (CEAPS — Cota para o Exercício da Atividade Parlamentar dos Senadores), comparando 3 modelos preditivos para prever despesas futuras com base no período de **2019 a 2022**.

> **Parte do desafio [#7DaysOfCode](https://7daysofcode.io/) de Data Science — Dia 3/7**

---

## 📋 Sobre o Projeto

Utilizando o dataset limpo gerado no [Dia 1 (Data Wrangling)](https://github.com/Bernardinense/ceaps-data-wrangling), este projeto constrói e compara **3 modelos de previsão** de séries temporais para estimar os gastos futuros dos senadores. Inclui tratamento adicional de dados, análise de série temporal, validação com dados reais e previsão dos próximos 3 meses.

### Modelos comparados

| Modelo | Abordagem | MAPE |
|--------|-----------|------|
| Baseline (Média) | Média dos últimos 3 meses | 16,9% |
| Prophet | Detecção automática de tendência e sazonalidade | 22,6% |
| **Sklearn (Regressão Linear)** | **Features manuais (mês, ano, trimestre, tendência)** | **13,3%** |

### Principais descobertas

| Descoberta | Detalhe |
|------------|---------|
| Série temporal | Gastos oscilam entre R$ 1,4M e R$ 2,8M sem tendência clara — relativamente estacionária |
| Sazonalidade | Padrão cíclico relacionado ao calendário legislativo, recesso e ciclos eleitorais |
| Impacto COVID-19 | Vale mínimo em meados de 2020 (~R$ 1,4M) |
| Melhor modelo | Sklearn (Regressão Linear) com MAPE de 13,3% |
| Surpresa | Prophet, especializado em séries temporais, teve o pior desempenho (22,6%) — possível causa: apenas 4 anos de dados |
| Limpeza adicional | 923 registros (1,33%) com datas incorretas corrigidos usando colunas ANO e MES como fonte confiável |

### Pipeline do projeto

1. **Preparação dos dados** — Correção de datas inconsistentes e agregação mensal
2. **Análise da série temporal** — Identificação de tendência, sazonalidade e outliers
3. **Divisão treino/teste** — Últimos 6 meses reservados para validação
4. **Modelo Baseline** — Média simples como referência
5. **Modelo Prophet** — Sazonalidade automática (yearly)
6. **Modelo Sklearn** — Regressão Linear com feature engineering manual
7. **Comparação de modelos** — RMSE e MAPE
8. **Previsão final** — Próximos 3 meses com o melhor modelo

---

## 🛠️ Tecnologias Utilizadas

- **Python 3.13**
- **Pandas** — Manipulação e agregação de dados
- **NumPy** — Operações numéricas
- **Prophet** — Modelo de séries temporais do Meta
- **Scikit-learn** — Regressão Linear, métricas de avaliação
- **Plotly** — Gráficos interativos (linha, barras, comparações)

---

## 📁 Estrutura do Projeto

```
ceaps-forecasting/
├── forecasting_ceaps.ipynb   # Notebook com pipeline completo de forecasting
├── README.md                  # Este arquivo
├── requirements.txt           # Dependências do projeto
├── LICENSE                    # Arquivo de Licença
└── .gitignore                 # Arquivos ignorados pelo Git
```

> Os gráficos e comparações são gerados automaticamente ao executar o notebook.

---

## 🚀 Como Executar

### 1. Clone o repositório
```bash
git clone https://github.com/Bernardinense/ceaps-forecasting.git
cd ceaps-forecasting
```

### 2. Instale as dependências
```bash
pip install -r requirements.txt
```

### 3. Obtenha o dataset limpo

Este projeto depende do dataset tratado no Dia 1:

1. Baixe os dados originais no [Portal de Dados Abertos do Senado Federal — CEAPS](https://www12.senado.leg.br/transparencia/dados-abertos-transparencia/dados-abertos-ceaps) (anos 2019 a 2022)
2. Execute o pipeline de limpeza do [ceaps-data-wrangling](https://github.com/Bernardinense/ceaps-data-wrangling) para gerar o arquivo `ceaps_4anos_limpo.csv`
3. Coloque o arquivo na raiz do projeto:

```
ceaps-forecasting/
├── ceaps_4anos_limpo.csv   ← aqui
├── forecasting_ceaps.ipynb
└── ...
```

### 4. Execute o notebook
```bash
jupyter notebook forecasting_ceaps.ipynb
```

---

## 🔗 Parte do Desafio #7DaysOfCode

Este projeto é o **Dia 3** de um desafio de 7 dias cobrindo o pipeline completo de Data Science:

| Dia | Projeto | Tema |
|-----|---------|------|
| 1 | [ceaps-data-wrangling](https://github.com/Bernardinense/ceaps-data-wrangling) | Limpeza e Tratamento de Dados |
| 2 | [ceaps-storytelling](https://github.com/Bernardinense/ceaps-storytelling) | Visualização e Storytelling |
| **3** | **ceaps-forecasting** | **Previsão com Prophet e Sklearn** |
| 4 | movie-recommendation-system | Sistema de Recomendação |
| 5 | movie-recommendation-api | API REST com FastAPI |
| 6 | ab-testing-hypothesis | Teste A/B e Validação de Hipóteses |

📌 Veja a jornada completa: [7DaysOfCode-DataScience](https://github.com/Bernardinense/7DaysOfCode-DataScience)

---

## 👤 Autor

**Bruno Corrêa** —  Engenheiro | Especialista em Ciência de Dados

[![LinkedIn](https://img.shields.io/badge/LinkedIn-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/bfpc7/)
[![GitHub](https://img.shields.io/badge/GitHub-black?style=flat&logo=github)](https://github.com/Bernardinense)

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.