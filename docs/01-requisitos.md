# Etapa 1 — Requisitos e granularidade

## Fala da área de negócio

> "Quero ver o faturamento e a quantidade vendida por loja, por produto e por dia. Também quero comparar com a meta mensal de cada loja. E preciso saber em qual região o cliente estava quando comprou, porque às vezes ele se muda."

**Pedido extra da diretoria:** faturamento também em dólar.

## Os 4 passos de Kimball aplicados

### 1. Processos de negócio

| Processo | Por quê |
| --- | --- |
| Vendas | Cada venda registrada no caixa/sistema gera dados de faturamento e quantidade |
| Metas | A definição da meta mensal de cada loja é outra atividade, com outra origem (CSV) e outra frequência |

> Processo é a **atividade** que gera dados. "Faturamento" e "quantidade" são métricas (fatos) **desse** processo.

### 2. Granularidade

| Fato | Uma linha = | Motivo |
| --- | --- | --- |
| `dw.fato_vendas` | um produto em um pedido (item de pedido) | É o nível mais detalhado da origem. Somar por dia, loja ou produto é feito depois; o contrário é impossível |
| `dw.fato_metas` | uma loja em um mês | É o nível em que a meta existe; não há meta por produto nem por dia |

### 3. Dimensões

| Dimensão | Principais atributos | Observação |
| --- | --- | --- |
| `dim_data` | data, dia, mês, ano, trimestre, dia da semana, fim de semana | Toda DW tem uma dimensão de data |
| `dim_loja` | nome, cidade, UF, **região** | Região da loja |
| `dim_produto` | nome, categoria, marca, importado (S/N) | |
| `dim_cliente` | nome, cidade, UF, **região** | **SCD tipo 2**: guarda o histórico de mudança de endereço |

### 4. Fatos (medidas)

| Fato | Medidas |
| --- | --- |
| `fato_vendas` | quantidade, valor_unitario, valor_desconto, valor_venda, valor_venda_usd |
| `fato_metas` | valor_meta |

## Bus matrix

| Processo | dim_data | dim_loja | dim_produto | dim_cliente | Grão |
| --- | --- | --- | --- | --- | --- |
| Vendas | X (dia) | X | X | X | item de pedido |
| Metas | X (mês) | X | | | loja × mês |

As dimensões `dim_data` e `dim_loja` são **conformadas**: as duas fatos usam exatamente as mesmas tabelas, e é isso que permite comparar venda com meta no Power BI.

## Perguntas em aberto para a área de negócio

- O faturamento é bruto ou líquido de desconto? *(proposta: guardar os dois)*
- Como tratar devoluções e cancelamentos?
- A meta é de faturamento bruto ou líquido?
- "Região" segue as 5 regiões do IBGE ou uma divisão comercial própria?
