# Dados de entrada (IBGE)

Arquivos originais do Instituto Brasileiro de Geografia e Estatística (IBGE), Censo Demográfico 2022, baixados da [página de downloads do Censo 2022](https://www.ibge.gov.br/estatisticas/sociais/saude/22827-censo-demografico-2022.html?=&t=downloads) e renomeados como indicado abaixo. Os arquivos já vêm agregados por município; nenhuma soma de setores censitários foi feita neste repositório.

| Arquivo | Caminho na página de downloads do IBGE | Uso |
|---|---|---|
| `ACM_SP.csv` | Censo 2022 > Agregados por Setores Censitários > Agregados por Município > Agregados por município – Características do domicílio 1 | Base consolidada |
| `ACM_SP2.csv` | Censo 2022 > Agregados por Setores Censitários > Agregados por Município > Agregados por município – Características do domicílio 2 | Base consolidada |
| `ACM_SP3.csv` | Censo 2022 > Agregados por Setores Censitários > Agregados por Município > Agregados por município – Características do domicílio 3 | Base consolidada |
| `ACM_basico_SP.csv` | Censo 2022 > Agregados por Setores Censitários > Agregados por Município > Agregados por município – Básico | Total de domicílios ocupados (V0007), população e área (densidade demográfica) |
| `pop_favelas_m.csv` | Censo 2022 > Favelas e Comunidades Urbanas > Características do entorno | População em favelas e comunidades urbanas; usada apenas como variável suplementar |

Os arquivos são consolidados por `2_NOTEBOOKS/1_BD_consolidacao.ipynb`, que gera `base_final_SP.csv` e `favelas_suplementar_SP.csv` em `1_DATA/processed/`.
