# Dashboard de vendas Porsche

Dashboard em um único arquivo HTML que responde três perguntas de negócio sobre 100 registros de vendas de carros Porsche nos Estados Unidos, de 2024 a 2027.

**Dashboard no ar:** https://caiocsdn.github.io/dashboard-vendas-porsche/

![Dashboard com a base inteira](prints/dashboard.png)

## Perguntas de negócio

| Pergunta | Por que importa | Resposta com a base inteira |
| --- | --- | --- |
| Qual linha sustenta a receita? | Mostra de quais carros o negócio depende. | A 911 traz 34% da receita com 24% das vendas. |
| A receita está crescendo? | Mostra a direção do negócio, e não só o total. | 2026 soma US$ 4,5 milhões, 34% acima de 2025. |
| Quanto da receita já foi entregue? | Venda registrada não é carro entregue. O que falta é trabalho e risco em aberto. | 42%. Faltam US$ 7,1 milhões, em 52 vendas. |

Os indicadores de topo são receita (US$ 12,2 milhões), vendas (93), ticket médio (US$ 131 mil) e valor cancelado (US$ 625 mil). Receita, vendas e ticket médio não contam as 7 vendas canceladas.

## Filtros

Dá para recortar por modelo ou linha, estado, cidade, ano da venda e forma de pagamento. Indicadores, gráficos e respostas são recalculados a cada filtro. Clicar em uma linha no primeiro gráfico abre os modelos dela.

### Exemplo: Estado = TX

![Dashboard filtrada pelo estado do Texas](prints/filtro-estado-texas.png)

| | Base inteira | Texas |
| --- | --- | --- |
| Receita | US$ 12,2 mi | US$ 2,0 mi |
| Vendas | 93 | 14 |
| Ticket médio | US$ 131 mil | US$ 145 mil |
| Receita entregue | 42% | 25% |

A dashboard também funciona no celular: [ver print](prints/celular.png).

## Tratamento da base

**Antes de ir para a IA.** A planilha já chegou à IA com uma coluna tratada ao lado de cada coluna que precisava de limpeza:

| Campo | Como estava | Como ficou |
| --- | --- | --- |
| Data | `03/14/2024`, `Dec 25th 2024` | `2024-03-14`, `2024-12-25` |
| Data impossível | `2024-02-30`, `April 31st, 2024` | `INVALID` |
| Preço | `$121k`, `USD 112.750`, `eighty two thousand USD` | `121000.00`, `112750.00`, `82000.00` |
| Quilometragem | `KM 18,900`, `zero miles` | `11744` (em milhas), `0` |
| Ano-modelo | `twenty twenty four` | `2024` |
| Pagamento | `bank-transfer`, `CASH` | `Bank Transfer`, `Cash` |
| Estado | `Washington`, `ma` | `WA`, `MA` |

**Durante a construção:**

- **Segunda regra para as datas `INVALID`.** Os 24 registros tinham dia impossível ou dia e mês em ordem trocada, mas o ano e o mês estavam no texto original. Eles foram recuperados, e o dia ficou como `00`.
- **Dados pessoais fora.** Nomes de clientes e de vendedores não entraram no HTML nem no CSV deste repositório.

**Limitações conhecidas:**

- 21 registros têm data posterior a 25/12/2026, dia em que a dashboard foi feita, e 8 deles já constam como entregues. Aparecem em amarelo no gráfico por trimestre e entram nos totais.
- As vendas 11, 18, 41 e 71 parecem ter dia e mês trocados. Foram mantidas como estavam, o que pode mudar o trimestre delas, mas não o ano.
- Com 100 registros, recortes pequenos variam muito com uma única venda.

## Prompt

A dashboard saiu deste prompt, enviado junto com a planilha:

> **O Que Criar**
>
> Uma dashboard em HTML, arquivo único, que responda perguntas de negócio sobre as vendas e fique no ar com link próprio.
>
> O que precisa funcionar:
>
> - Três perguntas de negócio escolhidas por você, cada uma respondida por um gráfico ou indicador;
> - Filtros que deixem recortar os dados, como modelo, cidade, ano ou método de pagamento;
> - Indicadores de topo, como total de vendas e receita;
> - Um visual coerente, com a paleta e a tipografia que você escolheu.
>
> Ideias para Evoluir
>
> - Trocar o filtro de cidade por estado e ver o que muda;
> - Atualizar a dashboard mandando o HTML atual junto com uma base nova;
> - Usar outra marca como referência visual e comparar o resultado;
> - Pedir uma versão no estilo dos componentes do Power BI;
> - Voltar à base crua e escrever uma segunda regra para os registros que ficaram `INVALID`;
> - Montar um agente com duas skills, uma que trata o dado e outra que desenha.

### O que mudou até a versão final

O texto do prompt não mudou: a dashboard foi gerada com um único pedido. As perguntas, a paleta e a tipografia ficaram a cargo da IA. O que mudou foi o resultado, durante os testes do próprio agente:

- O gráfico por trimestre estourava a largura da página e foi corrigido.
- O valor da receita invadia a coluna ao lado, e os indicadores foram reorganizados.
- Das ideias para evoluir, entraram o filtro por estado, ao lado do de cidade, e a segunda regra para os `INVALID`.

Um segundo pedido gerou este repositório, o README e os prints.

## Ferramenta

Foi usado **um agente com skill**: o Claude, com uma skill de visualização de dados que orienta a escolha de gráficos, cores e rótulos. O ChatGPT com Canvas não foi usado.

A página é HTML, CSS e JavaScript puro, sem biblioteca de gráficos. A paleta é amarelo, preto e branco, e a fonte é a Saira, carregada do Google Fonts.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| [index.html](index.html) | A dashboard, com os dados embutidos |
| [dados/vendas.csv](dados/vendas.csv) | A base tratada, sem nomes de pessoas |
| [prints/](prints) | Prints da base inteira, do filtro aplicado e do celular |

Para rodar no computador, baixe o `index.html` e abra no navegador.

Projeto de estudo, sem vínculo com a Porsche.
