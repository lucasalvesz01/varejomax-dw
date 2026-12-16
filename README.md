# DW VarejoMax

Data Warehouse em modelo estrela para uma rede fictícia de lojas, construído com **Azure Data Factory**, **ADLS Gen2** e **Azure SQL Database**, e consumido no **Power BI**.

> Projeto em construção, etapa por etapa. O contexto completo, as decisões e o andamento estão em [`context.md`](context.md).

## Arquitetura

```
Fontes (OLTP, CSV de metas, API PTAX)
  → ADLS Gen2 (raw)
  → Azure SQL: stg (staging)
  → Azure SQL: dw (estrela)
  → Power BI
Controle: ctl (log, watermark, qualidade)
```

## Estrutura de pastas

| Pasta | O que tem |
| --- | --- |
| `docs/` | Requisitos, modelo, dicionário de dados, mapeamento origem→DW, decisões (ADR) e diagramas |
| `infra/` | Passo a passo e scripts para criar os recursos no Azure |
| `fontes/` | Tudo o que simula os sistemas de origem (DDL do OLTP, CSV de metas, notas da API) |
| `data/` | Amostras locais (`sample/`) e arquivos brutos temporários (`raw/`, ignorado pelo Git) |
| `sql/` | Scripts do DW em ordem de execução: setup → staging → dimensões → fatos → qualidade → controle → performance |
| `adf/` | JSON dos pipelines, datasets, linked services e triggers (formato da integração Git do ADF) |
| `scripts/` | Scripts Python de apoio (gerar dados fake, testar a API) |
| `powerbi/` | Arquivo `.pbix` e notas do modelo semântico |

## Como rodar

Os passos de execução serão preenchidos a partir da Etapa 2.
