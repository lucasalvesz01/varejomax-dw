# infra/

Passo a passo para criar os recursos no Azure (Etapa 2). Cada recurso é criado **um de cada vez**, só depois de um "ok", e registrado abaixo.

**Padrões para todos os recursos**
- Assinatura: conta gratuita (crédito até ~07/01/2027). Ver [ADR 0002](../docs/decisoes/0002-estrategia-credito-azure.md).
- Resource group: `rg-varejomax-dw`.
- Região: **Brazil South**.

## Checklist (na ordem)

- [x] 1. Resource group `rg-varejomax-dw`
- [x] 2. Budget de R$ 110 (≈ US$ 20) com alerta por e-mail
- [ ] 3. Azure SQL Server lógico + banco `varejomax-oltp` ("Apply offer" + "Auto-pause the database until next month")
- [ ] 4. Banco `varejomax-dw` (mesmas opções de oferta gratuita)
- [ ] 5. Storage account com namespace hierárquico (ADLS Gen2) + container `raw`
- [ ] 6. Azure Data Factory (conectado ao Git, pasta `adf/`)

## Registro dos passos

<!-- Cada passo concluído ganha uma seção: data, cliques no portal, configurações escolhidas, equivalente em Azure CLI e problemas encontrados. -->

### Passo 1 — Resource group (2026-12-16)

- **Portal:** Grupos de recursos → + Criar → Básico → Marcas → Revisar e criar → Criar.
- **Configuração:** assinatura `Azure subscription 1`, nome `rg-varejomax-dw`, região Brazil South, tag `projeto = varejomax-dw`.
- **Custo:** zero (o resource group é só um agrupador).
- **Azure CLI (equivalente):**
  ```powershell
  az group create --name rg-varejomax-dw --location brazilsouth --tags projeto=varejomax-dw
  ```
- **Observação:** o botão verde **"Atualizar"** no topo do portal faz o upgrade para pay-as-you-go. Não clicar (ADR 0002).

### Passo 2 — Budget (2026-12-16)

- **Portal:** Assinaturas → Azure subscription 1 → Gerenciamento de Custos → Orçamentos → + Adicionar.
- **Configuração:** nome `budget-varejomax-dw`, escopo = **assinatura**, período mensal, valor **R$ 110**.
- **Alertas (tipo Real/Actual), por e-mail:** 50% (R$ 55), 80% (R$ 88) e 100% (R$ 110).
- **Custo:** zero. O budget **só avisa** (com algumas horas de atraso); não desliga nada.
- **Problema encontrado:** criei com o valor `20` achando que era em dólar, mas a assinatura fatura em **reais**, e o orçamento ficou em R$ 20 (≈ US$ 3,60). Corrigi para R$ 110. Lição: conferir a moeda de faturamento antes de definir valores.
- **Azure CLI (equivalente, referência):**
  ```powershell
  az consumption budget create --budget-name budget-varejomax-dw --amount 110 --category cost --time-grain monthly --start-date 2026-12-01 --end-date 2028-11-30
  ```
  (os alertas por e-mail são configurados com mais facilidade pelo portal)
