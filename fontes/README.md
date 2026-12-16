# fontes/

Simulação dos sistemas de origem da VarejoMax. Num trabalho real, essas fontes já existiriam; aqui nós as criamos para ter de onde extrair.

| Pasta | Fonte | Formato |
| --- | --- | --- |
| `oltp/` | Sistema de vendas (banco `varejomax-oltp`) | DDL + dados gerados por `scripts/` |
| `csv/` | Metas mensais por loja | Arquivo `.csv` enviado ao Data Lake |
| `api/` | Cotação PTAX do Banco Central | Notas sobre o endpoint e exemplos de resposta |
