# Dados do Observatório

Bases usadas na construção do painel em Power BI.

| Arquivo | Conteúdo | Linhas | Fonte |
|---|---|---:|---|
| `DADOS_RAIS_SJC_2024.xlsx` | Estabelecimentos de São José dos Campos (código IBGE `354990`) na RAIS Estabelecimentos, ano-base 2024, com 23 colunas em código | 42.362 | [RAIS – Ministério do Trabalho e Emprego](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/estatisticas-trabalho/rais/rais-2024) |
| `DADOS_CEP_SJC_2018.xlsx` | CEPs de São José dos Campos com bairro, zona e logradouro (aba `CEP SJC`) e a zona de cada bairro (aba `Zonas por bairro`) | 5.381 CEPs · 255 bairros | [Mendeley Data](https://data.mendeley.com/datasets/g97jb8fp57/1) |

## Números de conferência

- **Vínculos ativos:** 204.684
- **Estabelecimentos:** 42.362, dos quais 14.380 têm pelo menos um vínculo ativo
- **Ligação com bairro:** 95,9% dos estabelecimentos (94,8% dos vínculos) têm CEP encontrado na base de CEPs. Os demais aparecem no painel como `Bairro não identificado`.

## Observações

- A RAIS pública não traz CNPJ nem razão social. Os códigos (CNAE, porte, natureza jurídica etc.) são traduzidos pelas tabelas da [CONCLA/IBGE](https://concla.ibge.gov.br/) e pelo [dicionário da Base dos Dados](https://basedosdados.org/dataset/3e7c4d58-96ba-448e-b053-d385a829ef00?table=86b69f96-0bfe-45da-833b-6edc9a0af213).
- A base de CEPs vai até 2018, então CEPs criados depois disso ficam sem bairro.
- **Como a base foi gerada:** o notebook [`notebooks/01_filtro_RAIS_SJC.ipynb`](../notebooks/01_filtro_RAIS_SJC.ipynb) filtra a RAIS nacional para São José dos Campos (47.339 linhas). Em seguida, no Power Query do Power BI foram removidas as linhas duplicadas, e a base fica com os 42.362 estabelecimentos deste arquivo.
- O arquivo nacional da RAIS (`RAIS_ESTAB_PUB.txt`) não está no repositório por causa do tamanho.

## Licença da base de CEPs

ZIMMERMANN, Ivan. *Códigos de CEP do Brasil por UF, CIDADE, BAIRRO E LOGRADOURO (Brazil ZIP CODES)*. Mendeley Data, v1, 2019. DOI: [10.17632/g97jb8fp57.1](https://doi.org/10.17632/g97jb8fp57.1). Licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
