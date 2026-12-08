# Dicionário de dados: dataset multivariado do milho

| Coluna | Descrição | Unidade | Fonte | Defasagem (meses) |
|---|---|---|---|---|
| `data` | Mês de referência (primeiro dia) | AAAA-MM-01 | - | - |
| `preco_brl` | Indicador do milho ESALQ/B3, à vista (ALVO) | R$/saca 60 kg | CEPEA | - |
| `cambio_brl_usd` | Taxa de câmbio mensal | R$/US$ | Ipeadata | 1 |
| `exp_milho_mil_t` | Exportação de milho em grão (NCM 10059010) | mil t | Comex Stat/MDIC | 1 |
| `exp_milho_fob_usd_mi` | Valor FOB exportado | milhões de US$ | Comex Stat/MDIC | 1 |
| `oni` | Anomalia Niño 3.4 (média móvel de 3 meses; mês central) | °C | CPC/NOAA | 2 (pode ser revisado por até 2 meses) |
| `oni_fonte` | Origem do valor do ONI | texto | - | - |
| `safra_comercial` | Safra do milho do mês (fev a jan) | AAAA/AA | derivada | - |
| `vintage_usado` | Vintage CONAB usado no mês (as-of) | AAAA-MM | CONAB | <= t-1 |
| `meses_desde_vintage` | Idade do vintage usado | meses | derivada | - |
| `estoque_inicial_pit` | Estoque inicial da safra, como estimado no vintage | mil t | CONAB | point-in-time |
| `producao_pit` | Produção da safra, como estimada no vintage | mil t | CONAB | point-in-time |
| `estoque_final_pit` | Estoque final (de passagem, 31/jan) projetado no vintage | mil t | CONAB | point-in-time |
| `demanda_total_pit` | Consumo + exportação da safra no vintage | mil t | CONAB | point-in-time |
| `estoque_uso_pct_pit` | Estoque final / demanda total no vintage | % | derivada | point-in-time |
| `*_rev` | Mesmas variáveis CONAB na versão mais revisada de cada safra | idem | CONAB | LOOK-AHEAD: só exploratório |
| `<var>_l<k>` | Variável defasada k meses (k >= defasagem mínima) | idem | derivada | k meses |
