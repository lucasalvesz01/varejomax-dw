# infra/

Passo a passo para criar os recursos no Azure (Etapa 2). Cada recurso é criado **um de cada vez**, só depois de um "ok", e registrado abaixo.

**Padrões para todos os recursos**
- Assinatura: conta gratuita (crédito até ~07/01/2027). Ver [ADR 0002](../docs/decisoes/0002-estrategia-credito-azure.md).
- Resource group: `rg-varejomax-dw`.
- Região: **Brazil South**.

## Checklist (na ordem)

- [ ] 1. Resource group `rg-varejomax-dw`
- [ ] 2. Budget de US$ 20 com alerta por e-mail
- [ ] 3. Azure SQL Server lógico + banco `varejomax-oltp` ("Apply offer" + "Auto-pause the database until next month")
- [ ] 4. Banco `varejomax-dw` (mesmas opções de oferta gratuita)
- [ ] 5. Storage account com namespace hierárquico (ADLS Gen2) + container `raw`
- [ ] 6. Azure Data Factory (conectado ao Git, pasta `adf/`)

## Registro dos passos

<!-- Cada passo concluído ganha uma seção: data, cliques no portal, configurações escolhidas, equivalente em Azure CLI e problemas encontrados. -->
