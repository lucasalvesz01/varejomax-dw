# infra/

Passo a passo para criar os recursos no Azure (Etapa 2). Cada recurso é criado **um de cada vez**, só depois de um "ok", e registrado abaixo.

**Padrões para todos os recursos**
- Assinatura: conta gratuita (crédito até ~07/01/2027). Ver [ADR 0002](../docs/decisoes/0002-estrategia-credito-azure.md).
- Resource group: `rg-varejomax-dw`.
- Região: **Central US** para SQL, Storage e ADF; o resource group ficou em Brazil South. Ver [ADR 0003](../docs/decisoes/0003-regiao-central-us.md).

## Checklist (na ordem)

- [x] 1. Resource group `rg-varejomax-dw`
- [x] 2. Budget de R$ 110 (≈ US$ 20) com alerta por e-mail
- [x] 3. Azure SQL Server lógico + banco `varejomax-oltp` ("Apply offer" + "Auto-pause the database until next month")
- [x] 4. Banco `varejomax-dw` (mesmas opções de oferta gratuita)
- [x] 5. Storage account com namespace hierárquico (ADLS Gen2) + container `raw`
- [x] 6. Azure Data Factory (conectado ao Git, pasta `adf/`)

## Problemas recorrentes (runbook)

| Sintoma | Causa | Solução |
| --- | --- | --- |
| `Client with IP address 'x.x.x.x' is not allowed to access the server` | O IP da internet de casa é dinâmico e mudou | Portal → SQL servers → `sql-varejomax-dw-lucas` → Segurança → Rede → editar a regra `casa-lucas` com o IP novo (início = fim) → Salvar. Comparar o IP da mensagem com o IP da regra |
| `...without authenticating through MFA` ao criar uma regra pelo VS Code | O Azure exige MFA para criar/alterar/apagar recursos, e o login da extensão não tinha MFA | Fazer a operação pelo portal (que pede MFA) e ativar a verificação em duas etapas na conta Microsoft |
| `git push` rejeitado ("fetch first") | O ADF fez commits no GitHub que não estão no PC | `git pull` e depois `git push` |
| `Login failed for user` | Senha errada ou desatualizada na conexão salva | Editar a conexão no VS Code (ícone de lápis) com a senha do `.env` |
| Timeout na primeira conexão do dia | O banco serverless estava pausado e está acordando | Esperar 30–60 s e tentar de novo |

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

### Passo 3 — Servidor SQL + banco `varejomax-oltp` (2026-12-21)

- **Portal:** Bancos de dados SQL → + Criar → faixa **"Apply offer"** (oferta gratuita).
- **Básico:** RG `rg-varejomax-dw`, banco `varejomax-oltp`, servidor novo `sql-varejomax-dw-lucas` em **Central US**, autenticação **SQL + Microsoft Entra** (login SQL `sqladmin_varejomax`; admin Entra = minha conta).
- **Oferta gratuita conferida na revisão:** "First 32 GB storage free", "First 100,000 vCore seconds free", **Overage billing: Disabled** (= auto-pause até o mês seguinte), custo estimado 0.00 USD. Computação: Uso Geral serverless, Gen5, 2 vCores. Backup com redundância local.
- **Rede:** ponto de extremidade público; "Permitir serviços e recursos do Azure" = Sim; IP do cliente atual = Sim; TLS mínimo 1.2; política de conexão Default.
- **Segurança:** Microsoft Defender for SQL = **Agora não** (é pago).
- **Teste:** VS Code (extensão mssql, Login do SQL, Criptografar = Obrigatório) → `SELECT @@VERSION, DB_NAME(), SYSDATETIME();` retornou `Microsoft SQL Azure 12.0.2000.8`, banco `varejomax-oltp`.
- **Problemas encontrados:**
  1. Brazil South bloqueada para criar o servidor ("a sua assinatura não tem acesso...") → troquei para Central US ([ADR 0003](../docs/decisoes/0003-regiao-central-us.md)).
  2. A aba Rede veio com "Sem acesso" → mudei para ponto de extremidade público com as regras de firewall.
  3. `SYSDATETIME()` retorna **UTC** → converter para o horário de Brasília nas cargas do DW.
- **Azure CLI (equivalente, referência):**
  ```powershell
  az sql server create --name sql-varejomax-dw-lucas --resource-group rg-varejomax-dw --location centralus --admin-user sqladmin_varejomax --admin-password "<do .env>"
  az sql db create --name varejomax-oltp --server sql-varejomax-dw-lucas --resource-group rg-varejomax-dw --use-free-limit --free-limit-exhaustion-behavior AutoPause
  az sql server firewall-rule create --server sql-varejomax-dw-lucas --resource-group rg-varejomax-dw --name AllowAzureServices --start-ip-address 0.0.0.0 --end-ip-address 0.0.0.0
  ```

### Passo 4 — Banco `varejomax-dw` (2026-12-22)

- **Portal:** Bancos de dados SQL → + Criar → **Apply offer** → servidor **existente** `sql-varejomax-dw-lucas` (Central US).
- **Conferido na revisão:** Cobrança por excedente = **Desabilitado**, total estimado **Gratuito**, serverless Gen5 2 vCores, 32 GB, backup com redundância local, Defender = Agora não, ordenação `SQL_Latin1_General_CP1_CI_AS` (igual ao OLTP).
- **Rede:** herdada do servidor (nada a configurar).
- **Tag:** o assistente simplificado não mostrou a aba de rótulos → aplicada depois, no banco → Marcações → `projeto = varejomax-dw`.
- **Por que um banco separado do OLTP:** isolamento de carga de trabalho (consultas analíticas pesadas não afetam o sistema transacional) e cota gratuita própria por banco.
- **Azure CLI (equivalente, referência):**
  ```powershell
  az sql db create --name varejomax-dw --server sql-varejomax-dw-lucas --resource-group rg-varejomax-dw --use-free-limit --free-limit-exhaustion-behavior AutoPause --tags projeto=varejomax-dw
  ```

### Passo 5 — Storage Account ADLS Gen2 + container `raw` (2026-12-23)

- **Portal:** Contas de armazenamento → + Criar.
- **Básico:** nome `stvarejomaxdwlucas` (3–24 caracteres, só minúsculas e números, único no mundo), **Central US**, desempenho **Standard**, redundância **LRS**.
- **Avançado:** **namespace hierárquico = Habilitado** (é o que torna a conta um ADLS Gen2; irreversível na prática), transferência segura habilitada, acesso anônimo ao blob **desabilitado**, acesso por chave da conta habilitado (para o ADF; avaliar Managed Identity na Etapa 6), TLS 1.2, camada **Hot**.
- **Rede:** acesso público de todas as redes (mesmo trade-off do SQL, ADR 0003).
- **Proteção de dados:** exclusão temporária de blob e container por 7 dias; controle de versão e feed de alterações desabilitados.
- **Segurança:** Defender para Armazenamento desabilitado (é pago).
- **Tag:** `projeto = varejomax-dw`.
- **Container:** `raw`, nível de acesso **Privado**. Subpastas (`oltp/`, `metas/`, `ptax/` por data) serão criadas pelo ADF na Etapa 6.
- **Custo esperado:** centavos (por GB armazenado e por operação); não há oferta gratuita, sai do crédito.
- **Verificação:** Visão geral → Propriedades → Namespace hierárquico = Habilitado.
- **Problema encontrado:** na primeira revisão, o namespace hierárquico estava **Desabilitado**. Corrigido antes de criar, graças à conferência da tela de revisão.
- **Azure CLI (equivalente, referência):**
  ```powershell
  az storage account create --name stvarejomaxdwlucas --resource-group rg-varejomax-dw --location centralus --sku Standard_LRS --kind StorageV2 --hns true --access-tier Hot --min-tls-version TLS1_2 --allow-blob-public-access false --tags projeto=varejomax-dw
  az storage container create --name raw --account-name stvarejomaxdwlucas --auth-mode login
  ```

### Passo 6 — Azure Data Factory + integração com o GitHub (2026-12-23)

**6a. Criação**
- **Portal:** Data factories → + Criar.
- **Configuração:** nome `adf-varejomax-dw-lucas`, **Central US**, V2, Git = **configurar mais tarde**, ponto de extremidade público, **sem** rede virtual gerenciada (custo extra), criptografia padrão, tag `projeto = varejomax-dw`.
- **Custo:** zero com a fábrica parada; cobra-se por execução de atividade e por tempo de cópia.
- Não usar o botão "Exibir no Fabric (versão prévia)": é outro produto, fora do escopo.

**6b. Git (ADF Studio → Gerenciar → Configuração do Git)**
- Tipo **GitHub**, conta `lucasalvesz01`, repositório `varejomax-dw` (autorizei o app "Azure Data Factory" no GitHub; revogável em GitHub → Settings → Applications).
- Branch de colaboração **`main`**, branch de publicação **`adf_publish`** (criada no primeiro Publicar), **pasta raiz `/adf`**, sem importar recursos.
- Ao conectar, o ADF fez 2 commits na `main` criando `adf/publish_config.json`.
- **Salvar** = commit do JSON direto no GitHub (`main`). **Publicar** = implanta no serviço ativo (o que os triggers executam) e gera os templates ARM na `adf_publish`.
- **Regra:** o ADF faz commits no repositório → rodar **`git pull` antes de mexer no projeto pelo VS Code**, para evitar push rejeitado.
- **Azure CLI (equivalente, referência):**
  ```powershell
  az datafactory create --name adf-varejomax-dw-lucas --resource-group rg-varejomax-dw --location centralus --tags projeto=varejomax-dw
  ```
