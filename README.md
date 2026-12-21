# mvp-analise-dados-puc-rio
EDA da mortalidade por lesão autoprovocada × porte e PIB per capita nos municípios brasileiros (2019–2023) · MVP PUC-Rio

# Mortalidade por lesão autoprovocada nos municípios brasileiros (2019–2023)

**MVP — Análise de Dados e Boas Práticas · PUC-Rio**
**Autor:** Mateus Reis · **Matrícula:** 4052026001725 · **Data:** dezembro/2026

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1cj-D3caiXYs4-qdcT87_vUbbicSAyEMd?usp=sharing)

## Sobre o projeto

Análise exploratória da associação entre a taxa de mortalidade por lesão autoprovocada intencionalmente (CID-10 X60–X84) e dois indicadores municipais, o porte populacional e o PIB per capita, para os 5.570 municípios brasileiros no período de 2019 a 2023.

## Hipóteses

- **H1:** municípios de menor porte populacional apresentam taxas mais altas?
- **H2:** existe associação entre PIB per capita e taxa de mortalidade?
- **H3:** a associação com o PIB per capita se mantém dentro das faixas de porte?

## Principais resultados

- A taxa diminui com o porte: 11,06 por 100 mil hab./ano nos municípios com até 10 mil habitantes, contra 5,06 nos maiores de 500 mil.
- A correlação positiva entre PIB per capita e taxa no país (rho = 0,25) praticamente desaparece dentro das regiões: a **região funciona como fator de confusão**.
- As conclusões se mantêm sob alternativas de preparação dos dados, incluindo a suavização das taxas por Bayes empírico.

## Dados

| Arquivo | Fonte |
|---|---|
| Óbitos (SIM) | Ministério da Saúde / DATASUS |
| População estimada | IBGE (SIDRA, tabela 6579) |
| PIB municipal | IBGE (SIDRA, tabela 5938) |

Os dados foram obtidos do dataset [DataHub Brasil: Saúde, Economia e População](https://www.kaggle.com/datasets/rafatrindade/brazilian-kaggle-datahub) (licença CC0) e são baixados automaticamente pelo notebook via `kagglehub`. A base analítica resultante, agregada por município e sem informação individual, está em [`dados/base_analitica_municipios_2019_2023.csv`](dados/base_analitica_municipios_2019_2023.csv).

## Estrutura

```
├── mvp_mortalidade_lesao_autoprovocada.ipynb   # notebook principal
├── dados/
│   └── base_analitica_municipios_2019_2023.csv # base analítica final
└── README.md
```

## Como executar

Abra o notebook no Colab pelo botão acima e execute todas as células (Ambiente de execução → Executar tudo). O download do arquivo do SIM tem cerca de 1,5 GB e leva alguns minutos.
