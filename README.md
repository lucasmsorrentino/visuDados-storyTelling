# Dados e racismo estrutural no SUS em Curitiba

**Quando o campo raça/cor passou a ser obrigatório nas internações do SUS, o "sem informação" sumiu e a proporção de pessoas pretas e pardas internadas subiu para perto do que o Censo mostra para Curitiba.** O que parecia uma lacuna neutra nos dados era, em boa parte, subnotificação de pessoas não brancas.

![Proporção de raça/cor nas internações (AIH) por ano em Curitiba](proporcao_raca_por_ano_com_ignorados.png)

## O que os dados mostram

- **Até 2013**, perto de 68% das internações em Curitiba não tinham raça/cor registrada; **de 2014 a 2021**, perto de 27%.
- **Depois de outubro de 2022**, quando o campo virou obrigatório na Autorização de Internação Hospitalar (AIH), o "sem informação" cai a quase zero e as internações de pessoas pardas sobem de perto de 8% para 17% a 19%.
- Somadas, pretas e pardas chegam a cerca de 21% das internações, perto dos 24% de população preta ou parda de Curitiba no Censo 2022 do IBGE.
- **Por especialidade (2023 e 2024)**, a assimetria continua: pessoas brancas são 94% das internações em leitos de crônicos e 92% em reabilitação, contra 74% em pediatria e 63% em leito-dia pós-transplante.

![Distribuição racial por especialidade de leito, 2023 e 2024](heatmap_especialidades_raca_2023_2024.png)

## Como foi feito

Dados públicos de internações hospitalares do SUS (SIH/AIH) consultados pela [Base dos Dados](https://basedosdados.org/) no BigQuery, tratados com pandas e visualizados com matplotlib. A narrativa completa, com todos os gráficos, está no notebook [`trablho1.ipynb`](trablho1.ipynb) e no relatório [`trablhoVDS.pdf`](trablhoVDS.pdf).

Trabalho da disciplina Visualização de Dados e Storytelling (profa. Dra. Isabela Mantovani Fontana), especialização em Inteligência Artificial Aplicada da UFPR, 2025. Inspirado na tese de doutorado de André Marega Pinhel (USP, 2024).

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook trablho1.ipynb
```

A consulta à Base dos Dados exige um projeto no Google Cloud com o BigQuery ativado.
