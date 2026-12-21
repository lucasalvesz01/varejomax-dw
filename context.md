# context.md — DW VarejoMax

> Arquivo de contexto do projeto. Leia no início de cada sessão e atualize o **Status** (seção 7) e o **Diário** (seção 9) ao terminar cada etapa.
> Se for usar um assistente de IA no VS Code, mande este arquivo junto para ele entender onde estamos.

---

## 1. Objetivo

Projeto de portfólio para disputar uma vaga de **Engenheiro de Dados (Data Warehouse / Azure)**.

O objetivo é construir, do zero, um Data Warehouse em modelo estrela para a rede fictícia de lojas **VarejoMax**:

- ingestão de 3 fontes diferentes com **Azure Data Factory**;
- Data Lake (**ADLS Gen2**) → staging → DW no **Azure SQL Database**;
- dimensões com **SCD tipo 2**, fato com **carga incremental**;
- **log, tratamento de erros e qualidade de dados**;
- **documentação, linhagem** e um **Power BI** consumindo o DW.

### Requisitos da vaga → onde o projeto cobre

| Requisito da vaga | Onde aparece no projeto |
| --- | --- |
| ETL/ELT, integração e consistência | Etapas 3, 5 e 6 (`sql/01_staging`, `adf/`) |
| Fato e dimensões, modelagem dimensional | Etapas 1, 4 e 5 (`docs/01-requisitos.md`, `sql/02_dimensoes`, `sql/03_fatos`) |
| SQL avançado e otimização | Etapas 4, 5 e 8 (`sql/06_performance`) |
| Integridade referencial, rastreabilidade | Membro `-1`, colunas de auditoria, `ctl.log_execucao` |
| Diagnóstico de falhas e causa raiz | Etapa 9 (falha simulada + `docs/incidentes/`) |
| Documentação, linhagem, governança | Etapa 10 (`docs/`) |
| Levantamento de requisitos | Etapa 1 |
| Azure Data Factory | Etapa 6 |
| Grandes volumes e particionamento | Etapa 8 |

---

## 2. Como trabalhamos

- **Passo a passo:** cada etapa segue a ordem conceito → prática → entrega → registro no diário.
- Uma etapa só começa quando a entrega da anterior está **funcionando**.
- Toda decisão importante (escolher uma ferramenta, um padrão, um trade-off) vira um **ADR** em `docs/decisoes/`.
- Erros fazem parte do processo: anote no diário o que deu errado e como você resolveu (isso vira resposta de entrevista).
- Commits pequenos, com prefixo da etapa: `etapa-3: cria tabelas de staging`.

---

## 3. Cenário de negócio

**Fala da gerente comercial (reunião da Etapa 1):**

> "Quero ver o faturamento e a quantidade vendida por loja, por produto e por dia. Também quero comparar com a meta mensal de cada loja. E preciso saber em qual região o cliente estava quando comprou, porque às vezes ele se muda."

**Pedido extra da diretoria:** ver o faturamento também em dólar (os produtos importados são precificados com base no câmbio).

### Fontes de dados

| Fonte | Tipo | Conteúdo | Frequência |
| --- | --- | --- | --- |
| Sistema de vendas (OLTP) | Azure SQL Database `varejomax-oltp` | lojas, produtos, clientes, pedidos, itens de pedido | contínuo |
| Metas | Arquivo CSV no Data Lake | meta mensal de faturamento por loja | mensal |
| Câmbio | API PTAX do Banco Central (pública) | cotação diária do dólar | diária |

---

## 4. Stack e custos

Usamos as ferramentas pedidas na vaga. A estratégia de custo está no [ADR 0002](docs/decisoes/0002-estrategia-credito-azure.md).

### Conta Azure

- **Conta gratuita** criada em **08/12/2026**: US$ 200 de crédito por 30 dias, **até ~07/01/2027**.
- Enquanto não houver migração para pay-as-you-go, **não existe cobrança no cartão**. Quando o crédito ou o prazo acaba, a assinatura é **desativada** (os recursos ficam inacessíveis e depois são apagados).
- **Região: Central US** para SQL, Storage e ADF (Brazil South bloqueada para Azure SQL na conta gratuita; ver [ADR 0003](docs/decisoes/0003-regiao-central-us.md)). O resource group ficou em Brazil South.

| Camada | Ferramenta | Custo |
| --- | --- | --- |
| Orquestração / ETL | **Azure Data Factory** | Cobrado por execução de atividade e por DIU-hora das cópias: centavos com o nosso volume (sai do crédito na Fase 1) |
| Banco OLTP e DW | **Azure SQL Database** — 2 bancos na **oferta gratuita** (serverless) | 100.000 vCore-segundos + 32 GB por mês, por banco |
| Data Lake | **Azure Storage — ADLS Gen2** (container `raw`) | Centavos para poucos MB |
| Editor | VS Code + extensão **SQL Server (mssql)** | Grátis |
| Versionamento | Git + GitHub | Grátis |
| Geração de dados fake | Python + Faker | Grátis |
| Visualização | Power BI Desktop | Grátis |

### Fase 1 — crédito (até ~07/01/2027): arquitetura completa

- ADLS Gen2 com container `raw`.
- ADF com Copy, Lookup, ForEach e watermark.
- Bancos `varejomax-oltp` e `varejomax-dw`, os dois criados com **"Apply offer"** (oferta gratuita) e, no comportamento ao fim da cota, **"Auto-pause the database until next month"**. Nunca escolher "Continue using database for additional charges".
- **Budget de US$ 20** na assinatura, com alerta por e-mail.

### Fase 2 — após o crédito (só se eu migrar para pay-as-you-go): modo custo zero

- Remover o ADLS e os pipelines com Copy.
- ADF apenas orquestra: atividades Stored Procedure e Web.
- **Budget de US$ 1.**
- Bancos continuam na oferta gratuita com auto-pause.

### Regras para não gastar

1. **Antes de criar, alterar ou apagar qualquer recurso no Azure**, explicar o que vai acontecer e só seguir com um "ok".
2. Budget com alerta por e-mail desde o primeiro dia (US$ 20 na Fase 1, US$ 1 na Fase 2). **O alerta avisa, mas não bloqueia gastos.**
3. Azure SQL sempre na oferta gratuita com "Auto-pause the database until next month".
4. **Desconectar o VS Code do banco ao fim de cada sessão**: a conexão aberta impede o auto-pause e consome a cota gratuita.
5. Triggers do ADF rodando **no máximo 1 vez por dia**; durante o desenvolvimento, preferir execuções manuais.
6. Todo o projeto fica no resource group `rg-varejomax-dw`; excluir o que não estiver em uso.

### Proteção contra perda

Quando a assinatura for desativada, o que está só no Azure se perde. Por isso:
- todo o código fica no **GitHub**;
- o ADF fica **conectado ao Git** (os JSON ficam em `adf/`);
- os dados de origem são **recriáveis** pelos scripts Python em `scripts/`.

**Plano B** (se a cota ou a assinatura acabar): o SQL roda localmente no **SQL Server 2022 Developer** (grátis) ou em Docker, e o ADF fica só com execuções manuais.

---

## 5. Arquitetura

```
Fontes (OLTP, CSV, API PTAX)
   │  ADF: Copy Activity
   ▼
ADLS Gen2  /raw/<fonte>/<ano>/<mes>/<dia>/      ← arquivo bruto, nunca alterado
   │  ADF: Copy Activity
   ▼
Azure SQL  schema stg   ← cópia fiel da origem (ELT)
   │  ADF chama stored procedures
   ▼
Azure SQL  schema dw    ← modelo estrela (dim_*, fato_*)
   │
   ▼
Power BI (camada semântica)

Transversal: schema ctl → log de execução, watermark, resultados de qualidade
```

- Os recursos ficam em **Central US**, no resource group `rg-varejomax-dw` (ADR 0003).
- O diagrama acima é a **Fase 1** (com crédito): arquitetura completa, com ADLS e Copy Activity.
- **Fase 2** (custo zero, só se houver migração para pay-as-you-go): sem ADLS e sem Copy. O ADF só orquestra (atividade Web para a API PTAX e atividades Stored Procedure para as cargas `stg` → `dw`). A forma de levar o OLTP e as metas até o `stg` nessa fase fica para um ADR próprio, se a Fase 2 acontecer.

---

## 6. Convenções

**Nomes**
- Tudo em `snake_case`, minúsculo, sem acento.
- Schemas: `stg` (staging), `dw` (estrela), `ctl` (controle/log/qualidade).
- Tabelas: `stg.<fonte>_<tabela>`, `dw.dim_<nome>`, `dw.fato_<processo>`, `ctl.<nome>`.
- Surrogate key: `sk_<dimensao>` (`INT IDENTITY`). Chave de negócio (vinda da origem): `id_<entidade>_origem`.
- SCD tipo 2: `dt_inicio_vigencia`, `dt_fim_vigencia`, `fl_atual`.
- Membro desconhecido: `sk = -1` em todas as dimensões.
- Auditoria em toda tabela do DW: `dt_carga`, `id_execucao`, `fonte`.

**Scripts SQL**
- Numerados `NNN_descricao.sql` e executados em ordem.
- **Idempotentes:** rodar duas vezes não quebra nada nem duplica dados.

**ADF**
- Pipelines `pl_<acao>_<objeto>` (ex.: `pl_ingestao_oltp`).
- Datasets `ds_<sistema>_<objeto>`, linked services `ls_<sistema>`, triggers `tr_<frequencia>_<objeto>`.

---

## 7. Roadmap e status

As etapas mantêm o número original, mas a **ordem de execução mudou** para fazer primeiro o que depende do crédito (ADLS e Copy). Veja o [ADR 0002](docs/decisoes/0002-estrategia-credito-azure.md).

**Prazo:** concluir as Etapas 2 e 6 antes de **~07/01/2027**.

| Ordem | Etapa | Conceito principal | Entrega | Status |
| --- | --- | --- | --- | --- |
| 1º | 1 | Requisitos, 4 passos de Kimball, granularidade | `docs/01-requisitos.md` + bus matrix | Concluída |
| 2º | 2 | Ambiente Azure e fontes de dados | Recursos criados + OLTP populado + CSV de metas + teste da API | Em andamento |
| 3º | 6 | Azure Data Factory: ingestão | Pipelines fontes → `raw` (ADLS) → `stg` (cria os schemas e as tabelas `stg.*` necessárias) | — |
| 4º | 3 | Staging e ELT | Conferência origem × `stg` (contagens, tipos), ajustes no staging | — |
| 5º | 4 | Dimensões, surrogate key, SCD 2, membro -1 | `dw.dim_*` + procedures de carga | — |
| 6º | 5 | Fato e carga incremental com watermark | `dw.fato_vendas`, `dw.fato_metas` + orquestrador no ADF chamando as procedures | — |
| 7º | 7 | Log, erros e qualidade | `ctl.log_execucao`, regras de qualidade, retry | — |
| 8º | 8 | Performance | Índices, columnstore, particionamento (com antes/depois) | — |
| 9º | 9 | Diagnóstico e causa raiz | Falha simulada + relatório de incidente | — |
| 10º | 10 | Documentação, linhagem e Power BI | Dicionário, mapeamento, dashboard | — |

---

## 8. Decisões de modelagem (vindas da Etapa 1)

- **Processos de negócio:** (1) Vendas e (2) Metas. São duas tabelas fato separadas porque têm granularidades diferentes.
- **Granularidade de `dw.fato_vendas`:** uma linha = **um produto em um pedido** (item de pedido). É o nível mais detalhado; somar por dia, loja ou produto é feito depois.
- **Granularidade de `dw.fato_metas`:** uma linha = **uma loja em um mês**.
- **Dimensões:** `dim_data`, `dim_loja`, `dim_produto`, `dim_cliente`.
  - Região **não é uma dimensão própria**: ela é um atributo de `dim_loja` (região da loja) e de `dim_cliente` (região do cliente).
- **SCD tipo 2 em `dim_cliente`:** quando o cliente se muda, criamos uma nova linha e guardamos o histórico. Assim, cada venda fica ligada à região onde o cliente estava **no dia da compra**.
- **Câmbio:** a cotação PTAX do dia é usada para calcular `valor_venda_usd` na fato de vendas.

---

## 9. Diário de aprendizado

### 2026-11-22 — Etapa 1: Requisitos e granularidade

- **Aprendi:** o processo de negócio é a *atividade* que gera dados (vender, definir metas). Ele não se confunde com a métrica (faturamento). O grão vem antes de tudo, e o mais seguro é escolher o grão mais detalhado que a origem oferece.
- **Errei / não sabia:** confundi processo com métricas; não sabia o que era granularidade; coloquei região como dimensão; não reconheci SCD tipo 2.
- **Para entrevista:** "Antes de modelar, defino o processo e o grão. No meu projeto, a fato de vendas está no grão de item de pedido, e as metas ficam numa fato separada no grão loja × mês, porque granularidades diferentes não se misturam na mesma tabela."

---

## 10. Glossário rápido

| Termo | Significado curto |
| --- | --- |
| Grão (granularidade) | O que exatamente uma linha da fato representa |
| Fato | Tabela de eventos/medidas numéricas (valores, quantidades) |
| Dimensão | Tabela de contexto descritivo (quem, o quê, onde, quando) |
| Surrogate key | Chave artificial do DW (inteiro), independente da origem |
| Chave de negócio | ID que vem do sistema de origem |
| SCD tipo 1 | Sobrescreve o valor antigo (sem histórico) |
| SCD tipo 2 | Cria nova linha e guarda o histórico com vigência |
| Membro desconhecido (-1) | Linha "Não informado" usada quando a chave não é encontrada; evita perder vendas |
| Staging | Área de pouso: cópia fiel da origem, antes de transformar |
| ELT | Extrai, carrega bruto e transforma dentro do banco |
| Watermark | Marca da última carga (ex.: maior data carregada) usada na carga incremental |
| Idempotente | Pode rodar várias vezes com o mesmo resultado |
| Bus matrix | Tabela que cruza processos × dimensões compartilhadas |
| Linhagem | De onde cada dado veio e por quais transformações passou |
