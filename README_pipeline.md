# Pipeline de dados: previsão do preço do milho (multivariado)

## Ordem de execução (cada script é independente e grava em `database/processed/`)
| # | Script | Entrada (`database/...`) | Saída (`database/processed/`) |
|---|---|---|---|
| 1 | `ws_data_export_gov.py` | site da CONAB | `CONAB_milho_geral/*.xlsx` + manifesto |
| 2 | `parse_conab_oferta_demanda.py` | `CONAB_milho_geral/` | `conab_milho_oferta_demanda_vintages.csv` |
| 3 | `prep_cepea.py` | `CEPEA/cepea-consulta-*.xls` | `cepea_mensal.csv` |
| 4 | `prep_cambio.py` | `Cambio/Taxa_de_c*ipeadata*.csv` | `cambio_mensal.csv` |
| 5 | `prep_exportacao_milho.py` | `Exportacao/EXP_*.csv` | `exportacao_milho_mensal.csv` |
| 6 | `prep_oni.py` | `Clima/` (tabela original + complemento, ou `*.ascii.txt` oficial) | `oni_mensal.csv` |
| 7 | `build_dataset_multivariado.py` | os 5 CSVs acima | `dataset_multivariado_mensal.csv`, `dataset_multivariado_features.csv`, `relatorio_cobertura.csv`, `dicionario_dados.md` |

Os scripts ficam em `scripts/` e as pastas em `database/` ao lado dela (mesma raiz).
A pasta `resultado_referencia/` traz a saída gerada com os seus arquivos, para conferência.

## Decisões de modelagem embutidas
- Alvo: `preco_brl` (CEPEA, R$/saca). O preço em US$ não entra (é o R$ dividido pelo câmbio).
- Exportação: volume total de milho em grão (NCM 10059010), não só China.
- Anti-vazamento: câmbio e exportação com defasagem >= 1 mês; ONI >= 2 meses (mês central do
  trimestre + revisões); CONAB pelo último vintage publicado até t-1 (`*_pit`).
- `*_rev` (CONAB revisado) tem look-ahead: só para exploração, nunca para validação.

## Pontos em aberto (não resolvidos pelo código)
1. ONI: o complemento out/2025 a set/2026 foi transcrito à mão (1 casa decimal). Baixe o arquivo
   oficial do CPC (`*.ascii.txt`) para `database/Clima/` e o script passa a usá-lo como fonte única.
2. CEPEA: confirmar na fonte se o valor mensal é média do indicador diário ou último dia.
3. CONAB: faltam vintages 2024-02, 2026-02 e 2026-03 e nada depois de 2026-04 (conferir o scraper).
4. Fonte dos dados da CONAB: o rodapé do site indica CC BY-ND; confira os termos antes de publicar
   arquivos derivados no GitHub (versione os scripts e cite a fonte).
