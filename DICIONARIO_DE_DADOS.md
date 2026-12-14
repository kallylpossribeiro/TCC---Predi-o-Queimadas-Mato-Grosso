# Dicionário de dados da base espaço-temporal de Mato Grosso

Material complementar do TCC de Guilherme Kallyl Possmoser Ribeiro,
*Predição espaço-temporal de focos de calor em Mato Grosso utilizando
redes neurais artificiais e dados meteorológicos* (UFMT, 2026).

## Arquivos e chaves

- **BASE_MESTRA_2017_2024.parquet** — base histórica integrada com
  1.528.722 linhas, 3.666 regiões e 417 semanas ISO. As datas de início
  abrangem 2 de janeiro de 2017 a 23 de dezembro de 2024. Cada linha
  representa um hexágono em uma semana. A chave é `regiao_id` +
  `week_start`.
- **regioes_hex_mt_20km.gpkg** — camada vetorial `regioes_mt_20km`,
  com 3.666 geometrias recortadas pelo limite de Mato Grosso em
  SIRGAS 2000 / Brazil Polyconic (EPSG:5880). Cada hexágono regular
  tem lado nominal de 10 km e distância de 20 km entre vértices opostos.

Abra o Parquet em um leitor compatível com esse formato e o GeoPackage
em um sistema de informações geográficas. Relacione os arquivos pelo
campo `regiao_id`. Para obter um mapa semanal, filtre o Parquet pela
data `week_start` antes da junção.

## Base histórica

| Campo | Tipo | Unidade ou interpretação |
| --- | --- | --- |
| `regiao_id` | Texto | Identificador da região, de R0001 a R3666. |
| `week_start` | Data e hora sem fuso armazenado | Data da segunda-feira que inicia a semana ISO. Funciona como chave de calendário. |
| `ano_iso` | Inteiro | Ano ISO da semana. |
| `semana_iso` | Inteiro | Número da semana no ano ISO, de 1 a 53. |
| `temperatura_media_c` | Real | Temperatura média semanal do ar a 2 m, em °C. |
| `umidade_media_pct` | Real | Umidade relativa média semanal do ar a 2 m, em %. |
| `area_km2` | Real | Área da região após o recorte, em km². |
| `percentual_area` | Real | Área após o recorte dividida pela área nominal do hexágono inteiro, expressa em %. |
| `centro_lat` | Real | Latitude do centro do hexágono original, em graus decimais (EPSG:4326). |
| `centro_lon` | Real | Longitude do centro do hexágono original, em graus decimais (EPSG:4326). |
| `usa_fallback` | Booleano | Verdadeiro quando a região recebeu o ponto de grade mais próximo por ausência de ponto interno. |
| `distancia_fallback_m` | Real | Distância em metros entre o ponto representativo interno e o ponto de grade associado nesse procedimento, calculada em EPSG:5880. Vale zero nas demais regiões. |
| `quantidade_focos` | Inteiro | Número de detecções Aqua/MODIS (código AQUA_M-T) registradas no catálogo do INPE e atribuídas à região e à semana. |
| `fogo_ocorreu` | Inteiro | Indicador. Vale 1 se `quantidade_focos` for positiva e 0 nos demais casos. |

## Camada da malha

| Campo | Tipo | Unidade ou interpretação |
| --- | --- | --- |
| `fid` | Inteiro | Identificador interno do GeoPackage. |
| `geom` | MultiPolygon | Geometria da região após o recorte, em EPSG:5880. |
| `grid_col` | Inteiro | Índice da coluna na grade original. |
| `grid_row` | Inteiro | Índice da linha na grade original. |
| `centro_x_m` | Real | Coordenada x do centro do hexágono original, em metros (EPSG:5880). |
| `centro_y_m` | Real | Coordenada y do centro do hexágono original, em metros (EPSG:5880). |
| `area_km2` | Real | Área da região após o recorte, em km². |
| `percentual_hex_original` | Real | Área após o recorte dividida pela área nominal do hexágono inteiro, expressa em %. Corresponde a `percentual_area` no Parquet. |
| `regiao_id` | Texto | Identificador da região para junção com a base histórica. |
| `centro_lon` | Real | Longitude do centro do hexágono original, em graus decimais (EPSG:4326). |
| `centro_lat` | Real | Latitude do centro do hexágono original, em graus decimais (EPSG:4326). |

## Processamento e interpretação

- Os registros do INPE foram agrupados em semanas ISO em UTC. Zero na
  contagem indica ausência de detecções atribuídas àquela unidade no
  catálogo. A cobertura orbital efetiva permanece indeterminada.
- As médias diárias de temperatura e de ponto de orvalho a 2 m do
  ERA5-Land foram delimitadas em UTC−04:00. A umidade relativa foi
  estimada pela fórmula de Magnus em cada ponto de grade antes da
  agregação regional e semanal. Nas 115 regiões sem ponto interno,
  associou-se o ponto de grade mais próximo de um ponto representativo
  situado no interior da região.
- Os campos de centro se referem ao hexágono original. Nas células
  junto à fronteira, esse centro pode ficar fora da geometria recortada.
- O pacote contém a base integrada anterior à geração dos atributos
  preditivos e aos filtros de ajuste. O ajuste final excluiu as
  semanas-alvo ISO 14 a 20 de 2022 devido à suspeita de lacuna no
  catálogo e ao efeito das defasagens utilizadas na modelagem.

## Fontes e créditos

- Instituto Nacional de Pesquisas Espaciais (INPE), Programa Queimadas.
  Registros Aqua/MODIS filtrados, associados à malha e agregados por
  semana. A fonte informa a licença CC BY-SA 4.0 para seus dados e
  adaptações. [Programa Queimadas e condições de uso](https://data.inpe.br/queimadas/pages/secao_informacoes/faq/index.html)
  · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pt-br).
- Copernicus Climate Change Service, Climate Data Store. *ERA5-Land
  post-processed daily statistics from 1950 to present*. Os dados
  foram transformados em médias regionais semanais e usados no cálculo
  da umidade relativa. O catálogo identifica a licença como CC-BY.
  [Produto e licença](https://cds.climate.copernicus.eu/datasets/derived-era5-land-daily-statistics?tab=overview).
- Instituto Brasileiro de Geografia e Estatística (IBGE), Malha
  Municipal Digital de 2022. O limite estadual de Mato Grosso foi
  obtido por meio do pacote geobr e serviu ao recorte da malha
  hexagonal elaborada no TCC.
  [Malha Municipal do IBGE](https://www.ibge.gov.br/geociencias/organizacao-do-territorio/malhas-territoriais/15774-malhas.html).
