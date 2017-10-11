## Contextualização
A previsão de demanda é um assunto muito importante para as empresas de varejo, excesso de estoque pode significar prejuízo, assim como a falta de estoque pode levar a perda de um cliente
O objetivo desse estudo é analisar dados históricos de vendas, agrupar os produtos em categorias por suas similaridades e prever a venda dos meses seguintes através de um modelo estatístico.

## Dados
A primeira etapa do estudo é realizar uma análise exploratória da fonte de dados, reconhecer a estrutura, o tipo e o significado de cada variável é essencial antes de qualquer modelagem.
![](https://github.com/goncalvesluiz/desafio/blob/master/img_to_wiki/summary.png?raw=true)

## Tratamento dos dados
Com isso, os dados foram filtrados para considerar apenas os registros cujo process_status, fosse igual a “processado”, excluindo-se assim pedidos cancelados que não representariam uma venda de fato.
Foram considerados apenas os dados no intervalo de Junho de 2016 a Maio de 2017, visto que haviam poucos dias do mês de Junho de 2017, não sendo possível consolidar a vendas do mês e apenas um registro de Julho de 2017 que também foi desconsiderado.
## Agrupamento dos Dados
Para o agrupamento dos dados foi utilizada a função kmeans do R.
O k-means é um algoritmo de Clustering que divide as observações em K grupos de acordo com a similaridade e a distância entre os dados, por padrão é utilizada a distância euclidiana.
Para encontrar o valor mais apropriado de K foi utilizada a função kmeansruns() e o valor “bestk”.
Para este estudo foi utilizado k=4, portanto teremos 4 categorias.
Uma outra forma de classificar dados, é através de um agrupamento hierárquico, onde podemos visualizar os dados em um dendograma. É possível realizar essa classificação no R através da função hclust(). Porém para essa análise foi mais adequado o agrupamento do algoritmo k-means.

Após o agrupamento das observações, foi possível dividir o dataframe de acordo com os grupos gerados para facilitar as etapas seguintes, como por exemplo consolidar o volume de vendas mensalmente e transformar os dados no formato “timeseries” para a aplicação do modelo.

Segue abaixo o volume de vendas mensal para cada categoria gerada:
![](https://github.com/goncalvesluiz/desafio/blob/master/img_to_wiki/Rplot.png?raw=true)
![](https://github.com/goncalvesluiz/desafio/blob/master/img_to_wiki/Rplot01.png?raw=true)
![](https://github.com/goncalvesluiz/desafio/blob/master/img_to_wiki/Rplot02.png?raw=true)
![](https://github.com/goncalvesluiz/desafio/blob/master/img_to_wiki/Rplot03.png?raw=true)

## Modelagem
Devido as característica e tamanho da série temporal, o modelo utilizado foi o TBAT.
"TBATS models are variations of an exponential smoothing state space model with a Box-Cox statistical transformation using ARMA (autoregressive and moving average) errors.  A TBATS model incorporates a trigonometric representation of seasonal components into the model." (De Livera et. all 2010).


![](https://github.com/goncalvesluiz/desafio/blob/master/img_to_wiki/Rplot04.png?raw=true)

## Resultado
É possível realizar a previsão de séries temporais no R com a função predict.
Segue abaixo os resultados gerados da previsão de venda para os meses de Junho, Julho e Agosto de 2017 para cada uma das categorias.

### Categoria 1
![](https://github.com/goncalvesluiz/desafio/blob/master/img_to_wiki/Rplot05.png?raw=true)
<table style="height: 97px;" width="305">
<tbody>
<tr style="height: 24px;">
<td style="width: 152px; height: 24px;">MES</td>
<td style="width: 153px; height: 24px;">PREVIS&Atilde;O</td>
</tr>
<tr style="height: 24px;">
<td style="width: 152px; height: 24px;">JUN - 2017</td>
<td style="width: 153px; height: 24px;">518</td>
</tr>
<tr style="height: 24px;">
<td style="width: 152px; height: 24px;">JUL - 2017</td>
<td style="width: 153px; height: 24px;">843</td>
</tr>
<tr style="height: 25px;">
<td style="width: 152px; height: 25px;">AGO - 2017</td>
<td style="width: 153px; height: 25px;">840</td>
</tr>
</tbody>
</table>

### Categoria 2
![](https://github.com/goncalvesluiz/desafio/blob/master/img_to_wiki/Rplot06.png?raw=true)
<table style="height: 97px;" width="305">
<tbody>
<tr style="height: 24px;">
<td style="width: 152px; height: 24px;">MES</td>
<td style="width: 153px; height: 24px;">PREVIS&Atilde;O</td>
</tr>
<tr style="height: 24px;">
<td style="width: 152px; height: 24px;">JUN - 2017</td>
<td style="width: 153px; height: 24px;">7628</td>
</tr>
<tr style="height: 24px;">
<td style="width: 152px; height: 24px;">JUL - 2017</td>
<td style="width: 153px; height: 24px;">7886</td>
</tr>
<tr style="height: 25px;">
<td style="width: 152px; height: 25px;">AGO - 2017</td>
<td style="width: 153px; height: 25px;">8143</td>
</tr>
</tbody>
</table>


### Categoria 3
![](https://github.com/goncalvesluiz/desafio/blob/master/img_to_wiki/Rplot07.png?raw=true)
<table style="height: 97px;" width="305">
<tbody>
<tr style="height: 24px;">
<td style="width: 152px; height: 24px;">MES</td>
<td style="width: 153px; height: 24px;">PREVIS&Atilde;O</td>
</tr>
<tr style="height: 24px;">
<td style="width: 152px; height: 24px;">JUN - 2017</td>
<td style="width: 153px; height: 24px;">4190</td>
</tr>
<tr style="height: 24px;">
<td style="width: 152px; height: 24px;">JUL - 2017</td>
<td style="width: 153px; height: 24px;">4190</td>
</tr>
<tr style="height: 25px;">
<td style="width: 152px; height: 25px;">AGO - 2017</td>
<td style="width: 153px; height: 25px;">4190</td>
</tr>
</tbody>
</table>

### Categoria 4
![](https://github.com/goncalvesluiz/desafio/blob/master/img_to_wiki/Rplot08.png?raw=true)

<table style="height: 97px; width: 305px;">
<tbody>
<tr style="height: 24px;">
<td style="width: 152px; height: 24px;">MES</td>
<td style="width: 153px; height: 24px;">PREVIS&Atilde;O</td>
</tr>
<tr style="height: 24px;">
<td style="width: 152px; height: 24px;">JUN - 2017</td>
<td style="width: 153px; height: 24px;">5585</td>
</tr>
<tr style="height: 24px;">
<td style="width: 152px; height: 24px;">JUL - 2017</td>
<td style="width: 153px; height: 24px;">6025</td>
</tr>
<tr style="height: 25px;">
<td style="width: 152px; height: 25px;">AGO - 2017</td>
<td style="width: 153px; height: 25px;">6500</td>
</tr>
</tbody>
</table>



## Considerações Finais
Em futuras análises, seria interessante também considerar variáveis nominais para a determinação das categorias, como “Canais de Venda” e “Forma de Pagamento”, como também informações geográficas de onde cada pedido foi feito, visto que isso pode otimizar a logística dos estoques.
A série de dados atual é de apenas um ano, com mais dados históricos é possível aplicar outros modelos estáticos que poderiam trabalhar melhor a sazonalidade das vendas.



### Ferramentas
R e Rstudio
