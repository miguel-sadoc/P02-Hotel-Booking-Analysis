# P02 – Hotel Booking Analysis

Análise de 119.390 reservas de um hotel urbano (City Hotel) e um resort (Resort Hotel). O objetivo é entender os cancelamentos e propor três iniciativas de crescimento comercial.

**Resultado:** [relatório executivo](reports/executive_report.md)

## Dados

[Hotel Booking Demand, no Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand). Os dados não estão no repositório. Baixe o arquivo e salve em `data/hotel_bookings.csv`.

## Como executar

Na raiz do projeto, no Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Dependências: pandas, numpy, matplotlib, seaborn, pyarrow e ipykernel.

Execute primeiro o notebook 01, que gera `data/hotel_bookings_processed.parquet`. Os outros dois leem esse arquivo e não dependem um do outro.

| Ordem | Notebook | Conteúdo |
|---|---|---|
| 1 | [01_data_preparation](notebooks/01_data_preparation.ipynb) | Tipos, ausentes, datas e novas colunas |
| 2 | [02_exploratory_analysis](notebooks/02_exploratory_analysis.ipynb) | Correlação, WoE, IV e evolução no tempo |
| 3 | [03_business_analysis](notebooks/03_business_analysis.ipynb) | Indicadores, segmentos e iniciativas |

As figuras ficam em [`reports/figures`](reports/figures).
