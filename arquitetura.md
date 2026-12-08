# Arquitetura do pipeline

![Arquitetura do pipeline](arquitetura_pipeline.png)

## Camadas (padrão medalhão: bronze, prata, ouro)
O projeto segue o mesmo padrão de camadas usado em plataformas como o Databricks, implementado aqui de forma
local (arquivos + Python + DuckDB). Não usa Databricks: o objetivo é mostrar o **padrão**, que é independente
de ferramenta.

| Camada | Papel | No projeto |
|---|---|---|
| Bronze | dado bruto, como chegou, imutável | `database/<fonte>/` (xls, csv, xlsx) + manifesto SHA-256 da CONAB; tabelas `raw_*` no SQL |
| Prata | limpo, tipado, uma linha por mês, chave única | `scripts/prep_*.py` (saída em `database/processed/`) e `sql/01_staging.sql` (`stg_*`) |
| Ouro | pronto para consumo/modelagem, com as regras de negócio | `build_dataset_multivariado.py` e `sql/02_marts.sql` (`dataset_multivariado_mensal` e `_features`) |

Validações acompanham todas as camadas: asserts em Python, 15 testes em `sql/03_validacoes.sql` e a conferência
de paridade entre as duas implementações.

## Equivalência aproximada com uma plataforma de lakehouse (conceitual)
| Aqui | Em uma plataforma como Databricks (nomes de produto mudam; confira a documentação) |
|---|---|
| pastas `database/<fonte>/` | camada bronze em tabelas Delta, ingestão por Auto Loader ou jobs |
| `prep_*.py` / `01_staging.sql` | transformações bronze → prata (notebooks, SQL ou pipelines declarativos) |
| `02_marts.sql` | tabelas ouro |
| `03_validacoes.sql` | regras de qualidade ("expectations") nos pipelines |
| `run_sql_pipeline.py` | job/workflow orquestrando as etapas |
| manifesto SHA-256 | histórico de versões e linhagem do catálogo |

## Versão em Mermaid (editável, o GitHub renderiza; não renderizada na minha verificação)
```mermaid
flowchart LR
  subgraph F["Fontes e coleta"]
    A1["CEPEA (manual)"]
    A2["Ipeadata (download/API)"]
    A3["Comex Stat (download em lote)"]
    A4["CONAB (scraping)"]
    A5["ONI (tabela/arquivo CPC)"]
  end
  F --> B[("BRONZE: dado bruto")]
  B -->|"extração e limpeza"| S[("PRATA: 1 linha por mês")]
  S -->|"join e defasagens"| O[("OURO: dataset multivariado")]
  O --> M["EDA e SARIMAX"]
  V{{"Validações: Python, 15 testes SQL, paridade"}} -.-> B
  V -.-> S
  V -.-> O
```
