# scripts/

Scripts Python de apoio. Eles não fazem parte do pipeline de produção: servem para gerar dados e testar as fontes.

Previstos para a Etapa 2:

- `gerar_dados_oltp.py`: gera lojas, produtos, clientes e pedidos com a biblioteca Faker.
- `gerar_metas_csv.py`: gera o CSV de metas mensais por loja.
- `testar_api_ptax.py`: chama a API do Banco Central e mostra a resposta.

Ambiente: `python -m venv .venv` e depois `pip install -r requirements.txt`.
