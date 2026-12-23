# Tipologias de precariedade habitacional na Região Metropolitana de São Paulo a partir do Censo 2022

## Objetivo

Identificar tipologias de precariedade habitacional nos 39 municípios da Região Metropolitana de São Paulo (RMSP), a partir das características dos domicílios registradas no Censo Demográfico 2022, em diálogo com a meta 11.1 do Objetivo de Desenvolvimento Sustentável 11 (moradia adequada e serviços básicos). A proposta é analisar os municípios pelas suas características, e não resumi-los em uma pontuação única.

## Dados

Todos os dados são do Instituto Brasileiro de Geografia e Estatística (IBGE), Censo Demográfico 2022, e estão disponíveis na [página de downloads do Censo 2022](https://www.ibge.gov.br/estatisticas/sociais/saude/22827-censo-demografico-2022.html?=&t=downloads). Os arquivos originais estão em `1_DATA/raw/`, renomeados como indicado abaixo, e foram baixados já agregados por município. Nenhuma soma de setores censitários foi feita neste repositório.

| Arquivo no repositório | Caminho na página de downloads do IBGE |
|---|---|
| `ACM_SP.csv` | Censo 2022 > Agregados por Setores Censitários > Agregados por Município > Agregados por município – Características do domicílio 1 |
| `ACM_SP2.csv` | Censo 2022 > Agregados por Setores Censitários > Agregados por Município > Agregados por município – Características do domicílio 2 |
| `ACM_SP3.csv` | Censo 2022 > Agregados por Setores Censitários > Agregados por Município > Agregados por município – Características do domicílio 3 |
| `ACM_basico_SP.csv` | Censo 2022 > Agregados por Setores Censitários > Agregados por Município > Agregados por município – Básico |
| `pop_favelas_m.csv` | Censo 2022 > Favelas e Comunidades Urbanas > Características do entorno (população residente em favelas e comunidades urbanas, por município) |

- **Base consolidada:** `1_DATA/processed/base_final_SP.csv`, gerada por `1_BD_consolidacao.ipynb` a partir das Características do domicílio (1, 2 e 3) e do arquivo Básico, para os 645 municípios do estado de São Paulo. Do arquivo Básico, a base mantém o total de domicílios ocupados (V0007), usado como denominador dos domicílios improvisados.
- **Densidade demográfica:** a população (V0001) e a área de cada município são lidas diretamente de `1_DATA/raw/ACM_basico_SP.csv` no notebook de análise.
- **Variável suplementar:** `1_DATA/processed/favelas_suplementar_SP.csv`, gerada por `1_BD_consolidacao.ipynb`, com a população residente em favelas e comunidades urbanas de cada município (zero nos municípios sem favelas). Ela não entra no agrupamento e serve apenas para interpretar os grupos.
- **Unidade de análise:** município (39 municípios da RMSP, selecionados no notebook de análise).
- **Malha municipal:** IBGE, Malha Municipal 2022 (baixada diretamente pelo notebook).

A seleção das variáveis, com os critérios, as inclusões e as exclusões, está em [`docs/selecao_variaveis.md`](docs/selecao_variaveis.md).

## Estrutura

```
1_DATA/
  raw/          arquivos originais do IBGE (renomeados)
  processed/    base consolidada e variável suplementar (favelas)
2_NOTEBOOKS/
  1_BD_consolidacao.ipynb          consolidação da base
  2_AN_selecao_kmeans_RMSP.ipynb   seleção de variáveis, agrupamento, validação e resultados
3_OUTPUTS/      tabelas, gráficos e mapas
docs/           documentação da seleção de variáveis
```

## Como reproduzir

1. Baixe os arquivos do IBGE indicados na tabela acima, renomeie-os e coloque-os em `1_DATA/raw/`. Os arquivos já estão no repositório, então esta etapa só é necessária para conferir os dados na fonte.
2. Execute `2_NOTEBOOKS/1_BD_consolidacao.ipynb` e copie as saídas (`base_final_SP.csv` e `favelas_suplementar_SP.csv`) para `1_DATA/processed/`.
3. Execute `2_NOTEBOOKS/2_AN_selecao_kmeans_RMSP.ipynb`.

Os dois notebooks leem os dados diretamente deste repositório no GitHub, e o notebook de análise baixa a malha municipal diretamente do IBGE. Por isso, eles podem ser executados sem baixar os dados, desde que haja conexão com a internet.

Os notebooks foram desenvolvidos no Google Colab. As bibliotecas e versões estão em `requirements.txt`. O agrupamento usa semente fixa (`random_state=42`) para garantir a reprodutibilidade.

## Etapas da análise

1. Triagem estatística das 644 variáveis e mapeamento de redundâncias (correlação de Pearson, |r| ≥ 0,85).
2. Seleção pelos critérios conceituais (privação, dimensões da moradia adequada, variáveis simples).
3. Conversão das contagens em taxas, para eliminar o efeito do tamanho dos municípios.
4. Verificação de redundância entre as taxas e exclusão de variáveis sem variância.
5. Separação das variáveis de baixa ocorrência (presentes em menos de 5 municípios ou com prevalência máxima inferior a 0,07%), analisadas de forma suplementar.
6. Normalização Min-Max e ponderação por dimensão: cada variável é dividida pela raiz quadrada do número de variáveis da sua dimensão, para que as quatro dimensões tenham o mesmo peso no cálculo das distâncias.
7. Agrupamento por K-Means, com escolha do número de grupos pelo método do cotovelo, pelo coeficiente de silhueta e pela estabilidade.
8. Validação: estabilidade com 50 sementes, comparação com o agrupamento hierárquico de Ward (incluindo as alturas das junções), silhueta por município, sensibilidade aos limites de baixa ocorrência, sensibilidade à ponderação e à normalização (sem ponderação e escore Z) e comparação com um agrupamento apenas pela densidade demográfica.
9. Caracterização dos grupos pelas médias das variáveis, pela contribuição de cada variável e dimensão para a separação dos grupos, por mapas e pela análise de componentes principais (apenas para visualização).
10. Análise das variáveis suplementares: condições de baixa ocorrência e população em favelas e comunidades urbanas.

## Licença

Código sob licença MIT (ver `LICENSE`). Os dados são públicos e de autoria do IBGE.

---

**English summary.** Data and code for identifying housing precariousness typologies in the 39 municipalities of the São Paulo Metropolitan Region (Brazil), based on household characteristics from the 2022 Census (IBGE, municipal aggregates of the census tract data) and related to SDG target 11.1. Variables were selected through statistical screening and explicit conceptual criteria (see `docs/selecao_variaveis.md`), converted into rates, normalized (Min-Max), weighted by dimension (each variable divided by the square root of the number of variables in its dimension) and clustered with K-Means. Results were checked for stability (multiple seeds and Ward's hierarchical clustering) and sensitivity (low-occurrence thresholds, weighting and normalization). Low-occurrence conditions and the population living in favelas are analysed as supplementary variables.