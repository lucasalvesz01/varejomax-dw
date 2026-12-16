# sql/

Scripts do DW, executados **na ordem das pastas** e, dentro de cada pasta, na ordem numérica dos arquivos.

| Pasta | Conteúdo |
| --- | --- |
| `00_setup/` | Criação dos schemas `stg`, `dw` e `ctl` |
| `01_staging/` | Tabelas de staging (cópia fiel da origem) |
| `02_dimensoes/` | Tabelas e procedures de carga das dimensões (SCD 1/2, membro -1) |
| `03_fatos/` | Tabelas e procedures de carga das fatos (incremental) |
| `04_qualidade/` | Regras de qualidade de dados |
| `05_controle/` | Log de execução e watermark |
| `06_performance/` | Índices, columnstore, particionamento, comparativos antes/depois |

Regras:
- Nome dos arquivos: `NNN_descricao.sql` (ex.: `010_cria_schemas.sql`).
- Todo script é **idempotente**: use `IF NOT EXISTS`, `CREATE OR ALTER` e `MERGE`.
