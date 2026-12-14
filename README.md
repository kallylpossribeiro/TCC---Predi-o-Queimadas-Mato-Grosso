# TCC---Predi-o-Queimadas-Mato-Grosso
Base histórica semanal de focos de calor Aqua/MODIS e dados meteorológicos ERA5-Land em Mato Grosso (2017–2024), com malha hexagonal e dicionário de dados. Material complementar de TCC em Engenharia de Controle e Automação da UFMT.
# Base histórica de focos de calor e meteorologia em Mato Grosso

Este repositório reúne a base histórica, a malha hexagonal e o dicionário de dados do Trabalho de Conclusão de Curso *Predição espaço-temporal de focos de calor em Mato Grosso utilizando redes neurais artificiais e dados meteorológicos*, de Guilherme Kallyl Possmoser Ribeiro, do curso de Engenharia de Controle e Automação da Universidade Federal de Mato Grosso (UFMT), 2026.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| [`BASE_MESTRA_2017_2024.parquet`](BASE_MESTRA_2017_2024.parquet) | Base semanal que integra a contagem de detecções de focos de calor com a temperatura média do ar e a umidade relativa média. |
| [`regioes_hex_mt_20km.gpkg`](regioes_hex_mt_20km.gpkg) | Malha vetorial com 3.666 regiões hexagonais recortadas pelo limite de Mato Grosso. |
| [`DICIONARIO_DE_DADOS.md`](DICIONARIO_DE_DADOS.md) | Descrição das colunas, tipos, unidades de medida, chaves de junção e critérios de interpretação dos dados. |

## Base histórica

A base reúne **1.528.722 registros**, distribuídos entre **3.666 regiões** e **417 semanas ISO**. As datas de início das semanas vão de **2 de janeiro de 2017** a **23 de dezembro de 2024**.

Cada linha representa uma região em uma semana. A combinação de `regiao_id` e `week_start` identifica cada registro. O campo `week_start` indica a segunda-feira que inicia a semana ISO.

A coluna `quantidade_focos` contém o número de detecções do sensor MODIS a bordo do satélite Aqua, identificadas pelo código `AQUA_M-T` no catálogo do INPE. Uma contagem igual a zero indica que nenhuma detecção foi atribuída àquela região e semana no catálogo. A cobertura orbital efetiva permanece indeterminada, e a contagem corresponde a registros de detecção. Um mesmo incêndio pode gerar mais de um registro.

A base disponibilizada corresponde à etapa de integração das fontes, anterior à criação dos atributos preditivos e à aplicação dos filtros do ajuste final das redes.

## Malha hexagonal

O GeoPackage contém a camada `regioes_mt_20km`, no sistema de referência **SIRGAS 2000 / Brazil Polyconic (EPSG:5880)**. Os hexágonos originais têm lado nominal de **10 km** e distância de **20 km entre vértices opostos**, o que explica o `20km` no nome do arquivo. As células na fronteira foram recortadas pelo limite estadual e podem ter áreas menores.

## Como consultar os dados

1. Abra a base Parquet em uma ferramenta compatível, como pandas ou DuckDB.
2. Abra o GeoPackage no QGIS ou em outro sistema de informações geográficas.
3. Para montar um mapa semanal, filtre a base pela data em `week_start` e associe os registros à malha pelo campo `regiao_id`.

Consulte o [dicionário de dados](DICIONARIO_DE_DADOS.md) para verificar o significado de cada campo e as regras de processamento.

## Fontes dos dados

- **INPE, Programa Queimadas.** Detecções Aqua/MODIS associadas à malha e agregadas por semana. [Programa Queimadas](https://data.inpe.br/queimadas/pages/secao_informacoes/faq/index.html)
- **Copernicus Climate Change Service, ERA5-Land.** Estatísticas diárias de temperatura do ar e do ponto de orvalho a 2 m, usadas para compor os resumos semanais de temperatura e umidade relativa. [Produto ERA5-Land](https://cds.climate.copernicus.eu/datasets/derived-era5-land-daily-statistics?tab=overview)
- **IBGE, Malha Municipal Digital de 2022.** Fonte do limite estadual de Mato Grosso usado para recortar a malha hexagonal. [Malhas territoriais do IBGE](https://www.ibge.gov.br/geociencias/organizacao-do-territorio/malhas-territoriais/15774-malhas.html)
