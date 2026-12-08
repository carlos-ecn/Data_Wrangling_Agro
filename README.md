# Data Wrangling: previsão do preço do milho (dataset multivariado)

![Arquitetura do pipeline](docs/arquitetura_pipeline.png)

Pipeline de **coleta, limpeza e consolidação** de cinco fontes públicas numa base mensal para prever o preço
do milho (indicador CEPEA/ESALQ), em arquitetura de camadas **bronze → prata → ouro**, implementado em
**Python e em SQL** com resultado idêntico nos dois. A análise exploratória e a modelagem (SARIMAX) ficam no
projeto de séries temporais multivariadas.

## O problema
Prever o preço do milho com variáveis que o mercado acompanha (câmbio, exportações, clima e estoque/produção).
O risco real não é juntar as tabelas, é **usar informação que ainda não existia** no mês da previsão. O
pipeline trata isso na construção da base.

## Fontes
| Dado | Fonte | Coleta | Papel |
|---|---|---|---|
| Indicador do Milho ESALQ/B3 (R$/saca 60 kg, mensal) | [CEPEA](https://www.cepea.org.br/br/consultas-ao-banco-de-dados-do-site.aspx) | manual (cadastro e captcha) | alvo |
| Câmbio R$/US$ (comercial, venda, média mensal) | [Ipeadata](https://www.ipeadata.gov.br/) | download / API | regressor |
| Exportações de milho (NCM 10059010), 1997–2026 | Comex Stat / SECEX-MDIC | download em lote | regressor |
| Oferta e demanda: estoque e produção por safra | [CONAB](https://www.gov.br/conab/pt-br/atuacao/informacoes-agropecuarias/safras/series-historicas/graos) | scraping | regressor |
| Índice ONI (El Niño / La Niña) | [UNIFEI](https://meteorologia.unifei.edu.br/teleconexoes/indice.php?id=oni) (origem CPC/NOAA) | tabela / arquivo | regressor |

O que cada coleta exigiria para ser automatizada (e o que **não** deve ser automatizado) está em
`scripts/coleta_dados_referencia.py`.

## Arquitetura
Detalhes, equivalência com uma plataforma de lakehouse e versão em Mermaid: [`docs/arquitetura.md`](docs/arquitetura.md).

| Camada | O que contém |
|---|---|
| Bronze | arquivos como chegaram (`database/`), mais extração mínima em Python (.xls do CEPEA vira CSV de texto; blocos da CONAB) |
| Prata | uma linha por mês, tipos e números tratados, chave única (`prep_*.py` e `sql/01_staging.sql`) |
| Ouro | `dataset_multivariado_mensal` e `dataset_multivariado_features`, com as regras anti-vazamento |

## Duas implementações, uma verificação
- **Python** (`scripts/`): extração, limpeza por fonte e join. É a referência e cobre o que SQL não faz bem
  (scraping, parsing de Excel).
- **SQL** (`sql/`, DuckDB): a mesma transformação, de staging a marts, com 15 testes de dados. O
  `run_sql_pipeline.py` confere que o resultado é **idêntico** ao do Python (tolerância 1e-9). Detalhes e
  portabilidade para outros bancos em [`sql/README.md`](sql/README.md).

## Decisões de modelagem (anti-vazamento)
- **Calendário do alvo:** a amostra é a do CEPEA; nada é preenchido com valores futuros.
- **Defasagens pelo que estaria disponível:** câmbio e exportação, 1 mês; ONI, 2 meses (mês central do
  trimestre + revisões do CPC).
- **Estoque/produção da CONAB "point-in-time":** a CONAB revisa as estimativas todo mês. Cada mês usa o último
  *vintage* publicado até o mês anterior (`merge_asof` em Python; `ROW_NUMBER` em SQL) e a safra comercial do
  mês (fev a jan). Exemplo: o estoque final da safra 2023/24, como visto em dez/2024, era de ~4,4 Mt; na
  versão revisada é ~1,9 Mt. As colunas `*_rev` existem só para exploração.
- **Exportação:** volume total de milho em grão, não só China (participação pequena e instável).
- **Preço em US$ fora do modelo:** é o preço em R$ dividido pelo câmbio; usar os dois seria circular.

## Qualidade dos dados
- Python: cada `prep_*.py` falha alto (datas duplicadas, lacunas, faixas impossíveis, identidades contábeis da
  CONAB, `Date` do ONI diferente de `Ano/Mes`) e avisa quando uma variável termina antes do que a defasagem
  exige.
- SQL: 15 testes (`sql/03_validacoes.sql`); cada um deve devolver 0 linhas.
- Cobertura por coluna em `relatorio_cobertura.csv` e dicionário em `dicionario_dados.md` (gerados pelo build).

## Resultado
- Base mensal de **268 meses** (2004-07 a 2026-10), com 49 *vintages* da CONAB (2022-01 a 2026-04).
- Arquivo de features com **57 linhas sem nenhum nulo** (2022-02 a 2026-10): o estoque point-in-time só existe
  de 2022 em diante. Para amostras maiores, use câmbio, exportação e ONI desde 2004 sem o estoque.

## Como rodar
```bash
pip install -r requirements.txt
python scripts/ws_data_export_gov.py            # CONAB: baixa as planilhas
python scripts/parse_conab_oferta_demanda.py    # CONAB: consolida os vintages
python scripts/prep_cepea.py && python scripts/prep_cambio.py
python scripts/prep_exportacao_milho.py && python scripts/prep_oni.py
python scripts/build_dataset_multivariado.py    # ouro (Python)
python scripts/run_sql_pipeline.py              # ouro (SQL) + paridade com o Python
```
Os dados brutos não estão no repositório; veja `database/README.md` para onde colocar cada arquivo.

## Limitações conhecidas
- O ONI de out/2025 a set/2026 vem de um complemento transcrito do CPC (1 casa decimal); o ideal é usar o
  arquivo oficial `*.ascii.txt` (o `prep_oni.py` já o aceita como fonte única).
- Faltam os *vintages* da CONAB de 2024-02, 2026-02 e 2026-03 e nada existe depois de 2026-04.
- Não está confirmado na fonte se o valor mensal do CEPEA é média do indicador diário ou último dia.
- O coletor da CONAB foi testado offline (servidor simulado); a coleta das demais fontes está documentada, não
  automatizada.

## Fontes e licenças
Os dados pertencem às respectivas instituições (CEPEA, Ipeadata, Comex Stat, CONAB, CPC/UNIFEI). O site da
CONAB indica licença CC BY-ND; por isso o repositório versiona só o código e cita as fontes.

## Próximos passos
Análise exploratória (estacionariedade, correlação cruzada para escolher defasagens, decomposição sazonal),
baseline (naive sazonal e ARIMA) e SARIMAX, no projeto de séries temporais multivariadas.
