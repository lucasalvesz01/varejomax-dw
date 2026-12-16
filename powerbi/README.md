# powerbi/

Relatório Power BI conectado ao schema `dw` (Etapa 10).

- Conectar **somente** às tabelas `dw.dim_*` e `dw.fato_*`, nunca ao staging.
- Relacionamentos 1:N das dimensões para as fatos, pela surrogate key.
- Medidas DAX: Faturamento, Quantidade, Meta, % Atingimento da Meta, Faturamento USD.
