# Pipeline em SQL: como funciona e como portar

Mesma consolidação do pipeline em Python, escrita em SQL (DuckDB) e validada contra ele:
`database/processed/sql/*_sql.csv` é **idêntico** aos CSV do Python (tolerância 1e-9, conferido pelo
`run_sql_pipeline.py`).

```
scripts/extract_cepea_bruto.py   .xls do CEPEA -> CSV de texto (SQL não lê .xls)
sql/01_staging.sql               leitura dos brutos, tipos, números brasileiros, agregação, lacunas
sql/02_marts.sql                 joins, as-of join de vintages, defasagens (LAG)
sql/03_validacoes.sql            15 testes de dados (cada um deve devolver 0 linhas)
scripts/run_sql_pipeline.py      executa tudo, exporta e confere a paridade com o Python
```

## Mapa Python -> SQL (útil para entrevista)
| Python (pandas) | SQL |
|---|---|
| `groupby(["CO_ANO","CO_MES"]).sum()` em 30 CSV | `GROUP BY` sobre `read_csv('EXP_*.csv')` |
| `reindex(pd.date_range(...), fill_value=0)` | CTE recursiva de calendário + `LEFT JOIN` + `COALESCE` |
| `merge(..., how="left", validate="one_to_one")` | `LEFT JOIN` + checagem de cardinalidade (`COUNT(*)` antes/depois) |
| `merge_asof(direction="backward")` | `JOIN ... ON vintage_data <= t-1` + `ROW_NUMBER() ... ORDER BY vintage_data DESC` (rn = 1) |
| `shift(k)` | `LAG(coluna, k) OVER (ORDER BY data)` |
| `assert` / `raise` | consulta `-- CHECK:` que não pode devolver linhas |
| `pd.to_numeric(str.replace(",", "."))` | `CAST(REPLACE(REPLACE(x,'.',''),',','.') AS DOUBLE)` |

## Portabilidade (testado apenas no DuckDB)
| Trecho | DuckDB (usado) | PostgreSQL | BigQuery | SQL Server |
|---|---|---|---|---|
| Ler CSV | `read_csv(...)` | `COPY ... FROM` / tabela externa | tabela externa / `bq load` | `BULK INSERT` |
| Conversão tolerante | `TRY_CAST` | `CASE` + regex | `SAFE_CAST` | `TRY_CAST` |
| Montar data | `make_date(y,m,1)` | `make_date` | `DATE(y,m,1)` | `DATEFROMPARTS` |
| Somar 1 mês | `d + INTERVAL '1 month'` | igual | `DATE_ADD(d, INTERVAL 1 MONTH)` | `DATEADD(month,1,d)` |
| Regex | `regexp_matches` | `~` | `REGEXP_CONTAINS` | `LIKE` / `TRY_CONVERT` |
| Janela nomeada | `WINDOW w AS` | igual | igual | repetir o `OVER (...)` |
| CTE recursiva | `WITH RECURSIVE` | igual | `WITH RECURSIVE` | `WITH` (sem a palavra) |

As partes centrais (CTEs, `JOIN`, `ROW_NUMBER`, `LAG`, `CASE`) são ANSI e portam sem mudança.
