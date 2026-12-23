# Tipologias de precariedade habitacional na Região Metropolitana de São Paulo a partir do Censo 2022

## Objetivo

Identificar tipologias de precariedade habitacional nos 39 municípios da Região Metropolitana de São Paulo (RMSP), a partir das características dos domicílios registradas no Censo Demográfico 2022, em diálogo com a meta 11.1 do Objetivo de Desenvolvimento Sustentável 11 (moradia adequada e serviços básicos). A proposta é analisar os municípios pelas suas características, e não resumi-los em uma pontuação única.

## Dados

- **Fonte principal:** Instituto Brasileiro de Geografia e Estatística (IBGE), Censo Demográfico 2022, Agregados por Setores Censitários, tema Características dos Domicílios, agregados por município.
- **Unidade de análise:** município (39 municípios da RMSP).
- **Dados básicos:** IBGE, Censo Demográfico 2022, Agregados por Setores Censitários, arquivo Básico (`ACM_basico_SP.csv`), com o total de domicílios ocupados (V0007), usado como denominador dos domicílios improvisados, e a população e a área de cada município, usadas no cálculo da densidade demográfica.
- **Favelas e comunidades urbanas:** IBGE, Censo Demográfico 2022, Favelas e Comunidades Urbanas: Características do entorno, disponível na [página de downloads do Censo 2022](https://www.ibge.gov.br/estatisticas/sociais/saude/22827-censo-demografico-2022.html?=&t=downloads). Foi usada apenas a população residente em favelas e comunidades urbanas, como variável suplementar: ela não entra no agrupamento e serve apenas para interpretar os grupos. O arquivo `1_DATA/processed/favelas_suplementar_SP.csv` é gerado por `1_BD_consolidacao.ipynb`.
- **Malha municipal:** IBGE, Malha Municipal 2022 (baixada diretamente pelo notebook).

A seleção das variáveis, com os critérios, as inclusões e as exclusões, está em [`docs/selecao_variaveis.md`](docs/selecao_variaveis.md).

## Estrutura

```
1_DATA/
  raw/          arquivos originais do IBGE
  processed/    base consolidada e variável suplementar (favelas)
2_NOTEBOOKS/
  1_BD_consolidacao.ipynb          consolidação da base
  2_AN_selecao_kmeans_RMSP.ipynb   seleção de variáveis, agrupamento, validação e resultados
3_OUTPUTS/      tabelas, gráficos e mapas
docs/           documentação da seleção de variáveis
```

## Como reproduzir

1. Coloque os arquivos do IBGE em `1_DATA/raw/` (lista em `1_DATA/raw/README.md`).
2. Execute `2_NOTEBOOKS/1_BD_consolidacao.ipynb` e copie as saídas para `1_DATA/processed/`.
3. Execute `2_NOTEBOOKS/2_AN_selecao_kmeans_RMSP.ipynb`.

O notebook de análise lê a base consolidada, a variável de favelas e os dados básicos diretamente deste repositório no GitHub, e a malha municipal diretamente do IBGE. Por isso, ele pode ser executado sem baixar os dados, desde que haja conexão com a internet.

Os notebooks foram desenvolvidos no Jupyter. As bibliotecas e versões estão em `requirements.txt`. O agrupamento usa semente fixa (`random_state=42`) para garantir a reprodutibilidade.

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

**English summary.** Data and code for identifying housing precariousness typologies in the 39 municipalities of the São Paulo Metropolitan Region (Brazil), based on household characteristics from the 2022 Census (IBGE) and related to SDG target 11.1. Variables were selected through statistical screening and explicit conceptual criteria (see `docs/selecao_variaveis.md`), converted into rates, normalized (Min-Max), weighted by dimension (each variable divided by the square root of the number of variables in its dimension) and clustered with K-Means. Results were checked for stability (multiple seeds and Ward's hierarchical clustering) and sensitivity (low-occurrence thresholds, weighting and normalization). Low-occurrence conditions and the population living in favelas are analysed as supplementary variables.