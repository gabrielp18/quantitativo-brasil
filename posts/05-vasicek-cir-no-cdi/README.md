# 05 · Vasicek e CIR no CDI

<sub>Post de 18/12/2026 no LinkedIn · juros e renda fixa · **dado real**</sub>

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabrielp18/quantitativo-brasil/blob/main/posts/05-vasicek-cir-no-cdi/vasicek_cir_no_cdi.ipynb)

**A pergunta do post.** Com o CDI a 13,65% ao ano em dezembro de 2026, quanto tempo ele leva para voltar à média, e que preço essa volta dá a cada LTN?

**O que eu medi no artigo.** Pela história de 2003 a 2026, o CDI fecha metade da distância até a média em 2,95 anos, mas um bootstrap com o próprio modelo põe 90% das estimativas entre 1,5 e 4,4 anos, e só a janela de 2016 a 2026 dá 8,8. Com a média histórica de 9,56%, a LTN de 2032 sairia 11,9% mais cara que o preço do Tesouro Direto, e a média que reproduz as cinco LTN do dia é de 15,66%. Tudo isso está no [artigo do site](https://credieco.gabrielppires.com/artigos/cdi-volta-a-media-e-o-preco-da-ltn/).

**O que o notebook faz.** Os dois modelos de juro de curto prazo estimados por máxima verossimilhança com a densidade de transição exata, a meia-vida com bootstrap, o preço de cada LTN em fórmula fechada conferido contra o PU publicado e contra um Monte Carlo, e o teste fora da amostra de quem previu melhor o CDI desde 2008.

```math
dr_t = \kappa\,(\theta - r_t)\,dt + \sigma\,dW_t \qquad \text{meia-vida} = \frac{\ln 2}{\kappa} \qquad \text{PU} = 1000\,A(\tau)\,e^{-B(\tau)\,r_0}
```

<p align="center"><img src="img/fig3_ltn.png" width="720" alt="Curva de LTN do Tesouro Direto em 14/12/2026, de 13,67% a 14,44%, contra o Vasicek com a média histórica, que desce para 11,9% em cinco anos, e com a média que reproduz os preços do dia, que passa sobre os cinco pontos"></p>

| Passo | O que tem |
|---|---|
| 1. O CDI | a série 12 do SGS em três pedidos de até dez anos, a taxa contínua em base 252 e o último dia útil de cada mês |
| 2. Vasicek | a transição normal exata, a regressão que é a máxima verossimilhança e a meia-vida |
| 3. CIR | a transição qui-quadrado não central, o Nelder-Mead, a comparação de verossimilhança e o bootstrap da meia-vida |
| 4. O preço da LTN | as fórmulas fechadas dos dois modelos, a média neutra ao risco que reproduz o PU publicado e o Monte Carlo de 200 mil caminhos |
| 5. Previsão | o CDI médio de um, dois e três anos previsto fora da amostra pelo Vasicek, pelo CDI parado e pela taxa da LTN |
| Para mexer | atualizar a data, mudar a janela, soltar a velocidade na calibração e trocar o CDI pela Selic |

<p align="center"><img src="img/fig2_meia_vida.png" width="720" alt="Histograma da meia-vida reestimada em 2.000 histórias simuladas pelo Vasicek, concentrado entre 1,5 e 4,5 anos, com as estimativas de 2003 a 2026 (2,95 anos), de 2003 a 2015 (1,86) e de 2016 a 2026 (8,75)"></p>

**Os dados.** O notebook baixa o CDI diário (série 12 do SGS) e o histórico de preços e taxas do Tesouro Direto, cerca de 15 MB no total, e guarda tudo em `dados/` para não baixar de novo. Ele roda do começo ao fim em um a dois minutos, quase todos no Monte Carlo do passo 4. A data do estudo é `FIM = 14/12/2026`, e trocá-la pela de hoje refaz tudo com a curva do dia.

<sub>Banco Central: CDI diário (SGS 12). Tesouro Nacional: histórico de preços e taxas do Tesouro Direto. Modelos: Vasicek (1977) e Cox, Ingersoll e Ross (1985). Conteúdo educacional, sem recomendação de investimento.</sub> · [voltar](../../README.md)
