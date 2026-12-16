# adf/

Esta pasta segue o formato que o Azure Data Factory usa quando é conectado a um repositório Git (Etapa 6). Cada objeto vira um arquivo JSON:

| Pasta | Objeto | Padrão de nome |
| --- | --- | --- |
| `linkedService/` | Conexões (Azure SQL, ADLS, API HTTP) | `ls_<sistema>` |
| `dataset/` | Formato/estrutura dos dados de uma conexão | `ds_<sistema>_<objeto>` |
| `pipeline/` | Fluxos de atividades | `pl_<acao>_<objeto>` |
| `trigger/` | Agendamentos | `tr_<frequencia>_<objeto>` |

Senhas e chaves **nunca** ficam aqui: elas ficam no Azure Key Vault ou são configuradas direto no portal.
