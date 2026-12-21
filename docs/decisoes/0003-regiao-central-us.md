# ADR 0003 — Recursos de dados na região Central US

- **Data:** 2026-12-21
- **Status:** aceita
- **Altera:** a região definida nos ADRs [0001](0001-stack-azure.md) e [0002](0002-estrategia-credito-azure.md) (Brazil South)

## Contexto

- Ao criar o servidor Azure SQL em **Brazil South**, o portal retornou: *"A sua assinatura não tem acesso para criar um servidor na região selecionada"*. É uma restrição de capacidade comum em contas gratuitas, prevista como risco no ADR 0002.
- O resource group `rg-varejomax-dw` já tinha sido criado em Brazil South.

## Decisão

- O servidor `sql-varejomax-dw-lucas` e os bancos ficam em **Central US**, a primeira região testada que liberou a criação.
- **Storage (ADLS Gen2) e Data Factory também ficam em Central US**, para que os dados não trafeguem entre regiões.
- O resource group **continua em Brazil South**: a região de um RG só define onde ficam os metadados dele; os recursos dentro do grupo podem estar em outra região.

### Rede do servidor (decisão relacionada)

- Conectividade por **ponto de extremidade público**, com firewall:
  - **"Permitir que serviços e recursos do Azure acessem este servidor" = Sim**, necessário para o ADF;
  - regra com o IP do meu computador (o IP não é registrado no repositório, que é público).
- **Trade-off:** a regra "serviços do Azure" libera tráfego de qualquer recurso do Azure, inclusive de outros clientes; a proteção fica por conta da autenticação. Em produção, o correto seria um **private endpoint** ou um **Managed VNet** no ADF, mas os dois têm custo e complexidade fora do escopo deste projeto.

## Alternativas consideradas

- **Abrir um ticket de suporte pedindo acesso a Brazil South:** pode levar dias, e o crédito vence em ~07/01/2027.
- **East US 2, West US 3, North Europe:** equivalentes; Central US foi a primeira que funcionou.
- **SQL Server local (plano B):** perderia a parte de nuvem, que é o foco da vaga.

## Consequências

- Latência de ~120 ms entre o meu computador e o banco: irrelevante para desenvolvimento.
- **Residência de dados:** com dados reais de clientes, hospedar fora do Brasil teria implicações de LGPD e de política da empresa. Aqui os dados são fictícios (Faker), então não há impacto.
- O servidor roda em **UTC**: as datas precisam ser convertidas para o horário de Brasília na carga do DW (`AT TIME ZONE`).
- Quando o IP da minha internet mudar, preciso atualizar a regra de firewall no portal (servidor → Rede).
