# 02 · % do CDI contra CDI+

<sub>Post de 10/12/2026 no LinkedIn · juros</sub>

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabrielp18/quantitativo-brasil/blob/main/posts/02-percentual-do-cdi-contra-cdi-mais/percentual_do_cdi_contra_cdi_mais.ipynb)

**A pergunta do post.** Uma debênture a 110% do CDI e outra a CDI + 1,29% rendem a mesma coisa?

**O que eu medi no artigo.** Rendem no dia da compra, com o CDI a 13,65%, mas no % do CDI o prêmio é uma fração do próprio juro, e nove meses de cortes da Selic depois o papel a 110% pagava o equivalente a CDI + 0,99%, com o mesmo emissor e o mesmo risco. O ciclo real de 2023 a 2026, com o CDI diário do Banco Central, está no [artigo do site](https://credieco.gabrielppires.com/artigos/percentual-do-cdi-contra-cdi-mais/).

**O que o notebook faz.** As fórmulas de conversão são exatas e valem para qualquer CDI, e os caminhos de juro são sintéticos, com decisões do Copom que eu escrevi ou sorteei.

<p align="center"><img src="img/fig3_ciclo.png" width="720" alt="Um ciclo sintético de juro, o spread equivalente do papel a 110% do CDI e a diferença acumulada entre os dois papéis"></p>

| Seção | O que tem |
|---|---|
| 1. A conversão | spread equivalente exato, a regra de bolso $s \approx (p-1)\ln(1+c)$ e a conta de volta |
| 2. A grade | equivalência de 102% a 120% do CDI com o CDI de 6% a 15%, e o erro da regra de bolso |
| 3. Um ciclo dia a dia | R\$ 1 milhão em cada papel num ciclo de cortes e altas |
| 4. Milhares de ciclos | cinco mil caminhos do Copom e a aposta no juro médio que vem embutida no % do CDI |
| 5. O preço | quanto o mesmo alargamento custa na marcação com o CDI alto e com o CDI baixo |
| 6. Para mexer | trocar o roteiro do Copom e a persistência das decisões |

<p align="center"><img src="img/fig4_simulacao.png" width="720" alt="Cinco mil ciclos simulados: a diferença entre os papéis cai em linha reta com o CDI médio do período"></p>

<sub>Caminhos de juro sintéticos. Conteúdo educacional, sem recomendação de investimento.</sub> · [voltar](../../README.md)
