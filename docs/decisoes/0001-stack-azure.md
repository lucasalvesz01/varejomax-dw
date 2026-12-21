# ADR 0001 — Stack Azure com custo próximo de zero

- **Data:** 2026-11-22
- **Revisão:** 2026-12-12 (conta gratuita criada; ver [ADR 0002](0002-estrategia-credito-azure.md))
- **Status:** aceita

## Contexto

A vaga pede Azure Data Factory, SQL avançado e Data Warehouse. O projeto precisa usar essas ferramentas sem gerar custo relevante.

## Decisão

- Orquestração com **Azure Data Factory**. O custo vem das execuções de atividades e das cópias de dados (DIU-hora), o que dá centavos com o nosso volume.
- Bancos OLTP (`varejomax-oltp`) e DW (`varejomax-dw`) no **Azure SQL Database**, na **oferta gratuita** serverless (100.000 vCore-segundos e 32 GB por mês, por banco). Os dois bancos são criados com **"Apply offer"** e com o comportamento **"Auto-pause the database until next month"** ao fim da cota.
- Data Lake em **ADLS Gen2** (container `raw`), com custo de centavos.
- Todos os recursos em um único resource group (`rg-varejomax-dw`), na região **Brazil South**.
- **Budget com alerta por e-mail** na assinatura: US$ 20 enquanto houver crédito; US$ 1 se o projeto continuar em pay-as-you-go (detalhes no ADR 0002).

## Alternativas consideradas

- **Tudo local (SQL Server Developer + SSIS):** gratuito, mas foge da ferramenta pedida na vaga (ADF).
- **Microsoft Fabric:** relevante para o mercado, mas a vaga cita ADF explicitamente.

## Consequências

- Os triggers do ADF rodam no máximo 1 vez por dia.
- Se a cota do Azure SQL acabar, o banco pausa sozinho até o mês seguinte; nesse intervalo, o desenvolvimento continua no plano B (SQL Server local).

## Histórico de revisões

| Data | O que mudou | Por quê |
| --- | --- | --- |
| 2026-12-12 | Budget de US$ 5 → US$ 20 (fase com crédito) e US$ 1 (fase sem crédito); região Brazil South; nome exato das opções da oferta gratuita do Azure SQL | Conta gratuita criada com US$ 200 de crédito por 30 dias (ADR 0002) |
| 2026-12-16 | Budget configurado em **R$ 110** (≈ US$ 20); na Fase 2, US$ 1 ≈ R$ 6 | A moeda de faturamento da assinatura é BRL: o Cost Management usa a moeda da conta, não dólar |
