# 03 · LCRS, a régua de liquidez

<sub>Post de 12/12/2026 no LinkedIn · liquidez bancária</sub>

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabrielp18/quantitativo-brasil/blob/main/posts/03-lcrs-regua-de-liquidez/lcrs_regua_de_liquidez.ipynb)

**A pergunta do post.** O banco do seu CDB tem caixa para devolver o dinheiro se muita gente pedir o resgate na mesma semana?

**O que eu medi no artigo.** Com o balancete de setembro de 2026, conta a conta, 26 de 221 instituições ficam abaixo do mínimo de 100% da nova régua do Banco Central, que saiu em 10 de dezembro, e o déficit somado chega a R\$ 22,5 bilhões. A lista, o gráfico de cada instituição e a minha leitura estão no [artigo do site](https://credieco.gabrielppires.com/artigos/lcrs-regua-de-liquidez-bancos-medios/).

**O que o notebook faz.** Monta a régua do zero e aplica a 216 instituições inventadas, com o perfil de balanço dos grupos que aparecem no artigo. Nenhuma delas existe.

$$\text{LCRS} = \frac{\text{ALAQ}}{S_{30} - \min\left(E_{30},\ 0{,}75 \cdot S_{30}\right)}$$

<p align="center"><img src="img/fig1_lcrs_por_grupo.png" width="720" alt="LCRS de cada instituição sintética por grupo, com as réguas de 70% e de 100%"></p>

| Seção | O que tem |
|---|---|
| 1. O que a régua pede | a fórmula e a tabela dos fatores que mais pesam |
| 2. A conta | balanços sintéticos e a função que monta ALAQ, saídas e entradas nos três cenários |
| 3. Quem fica abaixo | o índice por grupo, o déficit de cada um e a conta aberta de uma instituição típica |
| 4. O artigo 14 | quanto o CDB vendido em plataforma decide o resultado de quem está perto da régua |
| 5. As hipóteses | instituições abaixo de 100% por cenário e por parte da renda fixa em título público |
| 6. Um trimestre depois | por que a lista muda pouco |
| 7. O banco do seu CDB | a razão de ativo líquido sobre captação, que qualquer investidor calcula |
| 8. Para mexer | montar o balanço de um banco que você conhece |

<p align="center"><img src="img/fig3_artigo14.png" width="720" alt="LCRS de um banco sintético conforme a parte do CDB vendida por plataforma"></p>

<sub>Balanços sintéticos. Norma: Resolução BCB nº 614, de 10/12/2026. Conteúdo educacional, sem recomendação de investimento.</sub> · [voltar](../../README.md)
