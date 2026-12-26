# Dashboard de logística

Painel em Power BI sobre custos e entregas de uma transportadora com 6 filiais. Fiz este projeto no Bootcamp da Alex Lage School, com a base de dados do curso.

## O que o painel responde

- **Custos:** a receita caiu? Quanto custa rodar cada filial e cada tipo de veículo, e quanto sobra de margem?
- **Entregas:** as entregas saem no prazo e completas? Quais são os motivos e as filiais com mais ocorrências?
- **Causas:** onde estão os atrasos? Para isso usei uma árvore hierárquica e uma página de principais influenciadores.

## O que os números mostram

| Ano | Pedidos | Receita de frete | Ticket médio | Margem |
|---|---|---|---|---|
| 2017 | 31.025 | R$ 27,5 mi | R$ 887 | 23,5% |
| 2018 | 30.488 | R$ 29,2 mi | R$ 957 | 26,3% |
| 2019 | 30.716 | R$ 31,5 mi | R$ 1.027 | 36,1% |
| 2020 | 30.244 | R$ 23,1 mi | R$ 765 | 23,1% |
| 2021 | 16.781 | R$ 15,6 mi | R$ 930 | 49,9% |

- **Em 2020 o problema foi preço.** Os pedidos quase não mudaram, mas o ticket médio caiu.
- **Em 2021 o problema foi volume.** Os pedidos caíram quase pela metade, e mesmo assim a margem foi a maior do período.
- **Niterói precisa de atenção.** Em 2021 foi a única filial com margem abaixo de 50% (25,8%).
- **O que derruba o OTIF é o prazo.** 99,0% dos pedidos saíram sem ocorrência, mas só 68,7% chegaram no prazo.

A análise completa, com a recomendação para a direção, está no [relatório](docs/Relatorio_Bootcamp.docx).

## Como foi feito

1. **Power Query:** ligação com as planilhas, tipos das colunas e separação de região, estado e cidade.
2. **Modelo:** pedidos e custos ligados a calendário, veículos, cidades e ocorrências.
3. **DAX:** margem, comparação com o ano anterior, ticket médio, tempo de entrega e OTIF. As medidas estão em [`docs/medidas.dax`](docs/medidas.dax).
4. **Visual:** página inicial, menu lateral e dica de tela personalizada.

O arquivo `.pbix` e as planilhas não estão aqui porque a base é do curso.

## Contato

[LinkedIn](https://www.linkedin.com/in/felipe-de-moraes-melo)
