# 06 · DV01 e duration no Tesouro

<sub>Post de 23/12/2026 no LinkedIn · risco de juro e renda fixa · **dado real**</sub>

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabrielp18/quantitativo-brasil/blob/main/posts/06-dv01-e-duration/dv01_e_duration.ipynb)

**A pergunta do post.** Quanto cada título do Tesouro perde quando a taxa sobe 1 ponto-base, e quanto erra quem multiplica esse número por 100 para estimar um choque de 100 pontos-base?

**O que eu medi no artigo.** Nos 26 títulos de fluxo fixo do Tesouro Direto de 14/12/2026, o DV01 de R\$ 1 milhão vai de R\$ 439 por ponto-base na LTN 2032 a R\$ 2.193 na NTN-B Principal 2050. Com a taxa 100 pontos-base acima, a duration sozinha exagera a perda em 0,11 ponto percentual do preço na LTN 2032 e em 2,32 na NTN-B Principal 2050, e somando a convexidade o maior erro do dia cai para 0,21. Tudo isso está no [artigo do site](https://gabrielppires.com/artigos/dv01-e-duration-do-tesouro/).

**O que o notebook faz.** Monta o fluxo de cada LTN, NTN-F, NTN-B e NTN-B Principal na convenção de 252 dias úteis, confere o preço contra o PU publicado e o VNA implícito das NTN-B, calcula a duration de Macaulay, a duration modificada, o DV01 e a convexidade de cada vencimento, refaz o preço do título inteiro com a taxa 100 pontos-base acima e abaixo e mede, no histórico do próprio Tesouro Direto, quantas vezes a taxa andou isso em um mês.

```math
D = \frac{1}{\text{PU}} \sum_i t_i \frac{F_i}{(1+y)^{t_i}} \qquad \text{DV01} = \frac{D}{1+y} \times \text{PU} \times 0{,}0001 \qquad \frac{\Delta \text{PU}}{\text{PU}} \approx -D_{\text{mod}}\,\Delta y + \tfrac{1}{2}\,C\,\Delta y^2
```

<p align="center"><img src="img/fig3_preco_taxa.png" width="720" alt="Variação do preço da NTN-B Principal 2050 contra a variação da taxa, de -300 a +300 pontos-base: a curva do preço refeito fica acima da reta da duration nos dois lados, e com +100 bps o preço cai 19,61% enquanto a duration diz 21,93%"></p>

| Passo | O que tem |
|---|---|
| 1. O preço | o histórico do Tesouro Direto, o calendário de 252 dias úteis, o fluxo de cada título e o PU conferido contra o publicado, com o VNA implícito das NTN-B |
| 2. Duration | a duration de Macaulay de cada vencimento contra o prazo, com e sem cupom |
| 3. Duration modificada | a derivada do preço na convenção do Tesouro e o erro da fórmula com (1 + y/2) |
| 4. DV01 | o DV01 por título e por R\$ 1 milhão, conferido contra o preço refeito com 1 ponto-base de diferença |
| 5. Choque de 100 bps | a convexidade e o preço do título inteiro refeito com a taxa 100 pontos-base acima e abaixo, contra a duration sozinha e com a convexidade |
| 6. O tamanho do choque | a variação da taxa da LTN de três anos e da NTN-B de dez anos em um dia, um mês e três meses, desde 2005 |
| Para mexer | atualizar a data, aumentar o choque, montar um hedge pela razão dos DV01, somar uma carteira e inclinar a curva |

<p align="center"><img src="img/fig4_erro_100bps.png" width="720" alt="Erro da aproximação num choque de 100 pontos-base em cada um dos 26 títulos, contra a duration modificada: só com a duration o erro cresce até 2,72 pontos percentuais do preço, e com a convexidade fica abaixo de 0,21"></p>

**Os dados.** O notebook baixa o histórico de preços e taxas do Tesouro Direto, cerca de 15 MB, e guarda em `dados/` para não baixar de novo. Ele roda do começo ao fim em menos de um minuto e usa só numpy, pandas e matplotlib. A data do estudo é `DIA = 14/12/2026`, e trocá-la por outro dia útil do arquivo refaz tudo com a curva daquele dia.

<sub>Tesouro Nacional: histórico de preços e taxas do Tesouro Direto (Tesouro Transparente, dado aberto). Conteúdo educacional, sem recomendação de investimento.</sub> · [voltar](../../README.md)
