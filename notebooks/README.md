# Notebooks

Código em Python usado para extrair os dados da RAIS e preparar a base do painel. O notebook foi desenvolvido no Google Colab e pode ser aberto no próprio GitHub, no Colab ou no Jupyter.

## ⭐ Filtro da RAIS 2024 para São José dos Campos

[![Ver o notebook](https://img.shields.io/badge/Ver_o_notebook-01__filtro__RAIS__SJC-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](01_filtro_RAIS_SJC.ipynb)
[![Abrir no Colab](https://img.shields.io/badge/Abrir_no-Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/fsjuao/observatorio-inovacao-sjc/blob/main/notebooks/01_filtro_RAIS_SJC.ipynb)

## Todos os notebooks

| Nº | Notebook | O que faz | Entrada | Saída | Linhas |
|:---:|---|---|---|---|:---:|
| 01 | [`01_filtro_RAIS_SJC.ipynb`](01_filtro_RAIS_SJC.ipynb) | Lê a RAIS Estabelecimentos nacional e filtra os estabelecimentos de São José dos Campos (código IBGE `354990`) | `RAIS_ESTAB_PUB.txt` (12.643.067 linhas) | `df_sjc.csv` | 47.339 |

## Caminho dos dados até o painel

```
RAIS_ESTAB_PUB.txt  ──►  01_filtro_RAIS_SJC.ipynb  ──►  df_sjc.csv  ──►  Power Query (Power BI)  ──►  DADOS_RAIS_SJC_2024.xlsx
   12.643.067 linhas       filtro do município          47.339 linhas      remoção de duplicadas         42.362 linhas
```

## Como executar

1. Baixe o arquivo `RAIS_ESTAB_PUB.txt` da RAIS 2024 no site do [Ministério do Trabalho e Emprego](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/estatisticas-trabalho/rais/rais-2024). Ele não está no repositório por causa do tamanho.
2. Coloque o arquivo na mesma pasta do notebook. No Colab, envie pelo painel de arquivos ou monte o Google Drive.
3. Execute as células em ordem. O arquivo `df_sjc.csv` é gravado na mesma pasta.

**Requisitos:** Python 3 e pandas.

## Onde estão os outros materiais

- **Bases usadas no painel:** [`dados/`](../dados/README.md)
- **Painéis de cada sprint:** [`dashboards/`](../dashboards/README.md)
- **Resumo de cada entrega (MVP):** [`MVP/`](../MVP/README.md)
- **Relatórios das sprints:** [`relatorios/`](../relatorios/README.md)
