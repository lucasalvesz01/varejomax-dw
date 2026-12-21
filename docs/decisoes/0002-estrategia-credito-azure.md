# ADR 0002 — Estratégia de uso do crédito da conta gratuita do Azure

- **Data:** 2026-12-12
- **Revisão:** 2026-12-16 (o budget fica em reais: US$ 20 ≈ R$ 110; ver histórico do [ADR 0001](0001-stack-azure.md))
- **Status:** aceita

## Contexto

- A conta gratuita do Azure foi criada em **08/12/2026**, com **US$ 200 de crédito válidos por 30 dias** (até ~07/01/2027).
- Sem migrar para pay-as-you-go não há cobrança no cartão: quando o crédito ou o prazo acaba, a assinatura é desativada, os recursos ficam inacessíveis e, depois de um tempo, são apagados.
- As partes do projeto que mais dependem de recursos pagos são o **Data Lake (ADLS Gen2)** e as **cópias de dados do ADF (Copy Activity)**. Os bancos Azure SQL podem continuar na oferta gratuita mesmo depois do crédito, desde que a assinatura seja pay-as-you-go.

## Decisão

Dividir o projeto em duas fases e reordenar o roadmap.

### Fase 1 — com crédito (até ~07/01/2027)

- Arquitetura completa: ADLS Gen2 (container `raw`), ADF com Copy, Lookup, ForEach e watermark, bancos `varejomax-oltp` e `varejomax-dw`.
- Região **Brazil South** em todos os recursos.
- Bancos na **oferta gratuita** ("Apply offer"), com **"Auto-pause the database until next month"**. Nunca "Continue using database for additional charges".
- **Budget de US$ 20** na assinatura, com alerta por e-mail.

### Fase 2 — sem crédito (só se houver migração para pay-as-you-go)

- Modo custo zero: remover o ADLS e os pipelines com Copy.
- O ADF apenas orquestra (atividades Stored Procedure e Web).
- **Budget de US$ 1.**

### Nova ordem do roadmap

Etapa 1 → **Etapa 2** (ambiente e fontes) → **Etapa 6** (ADF: ingestão das fontes até o staging) → Etapas 3, 4 e 5 (staging, dimensões SCD 2, fato incremental) → Etapa 7 (log e qualidade) → Etapas 8, 9 e 10 (performance, causa raiz, documentação e Power BI).

### Proteção contra perda

- Todo o código no **GitHub**.
- ADF **conectado ao Git**, com os JSON em `adf/`.
- Dados de origem **recriáveis** por scripts Python.

## Alternativas consideradas

- **Usar só os serviços sempre gratuitos desde o início:** sem risco de gasto, mas eu perderia a prática com ADLS e Copy Activity, que são o centro do requisito "Azure Data Factory" da vaga.
- **Migrar para pay-as-you-go logo no início:** dá mais tempo, mas abre a porta para cobrança real no cartão sem necessidade.
- **Fazer tudo localmente e usar o Azure só no fim:** o crédito expiraria sem uso, e a parte de nuvem ficaria para o último momento.

## Consequências

- **Prazo apertado:** as Etapas 2 e 6 precisam terminar antes de ~07/01/2027.
- A Etapa 6 cria as tabelas de staging de que precisa; a Etapa 3 passa a ser de conferência e ajustes do staging.
- **Budget só avisa, não bloqueia:** o controle real de gastos é a disciplina (pedir "ok" antes de criar recursos, apagar o que não estiver em uso, desconectar o VS Code dos bancos ao fim da sessão).
- Os alertas de custo do Azure podem chegar com algumas horas de atraso.
- **Risco:** contas gratuitas às vezes não conseguem criar Azure SQL em certas regiões por falta de capacidade. Se isso acontecer em Brazil South, a troca de região vira um novo ADR.
- **Pendência para a Fase 2:** sem Copy Activity, será preciso decidir como o OLTP e o CSV de metas chegam ao `stg`. Isso fica para um ADR próprio, se a Fase 2 acontecer.
