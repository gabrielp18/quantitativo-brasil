# 07 · Repasse do dólar ao IPCA

<sub>Post de 31/12/2026 no LinkedIn · inflação e câmbio · **dado real**</sub>

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabrielp18/quantitativo-brasil/blob/main/posts/07-repasse-do-dolar/repasse_do_dolar.ipynb)

**A pergunta do post.** O dólar médio de novembro de 2026 ficou 10,4% acima do de outubro. Quanto disso chega ao IPCA, em quanto tempo, e o Focus já pôs isso na conta?

**O que eu medi no artigo.** Com projeções locais e origens desde 2003, 10% de alta do dólar levam 1,2 ponto percentual ao IPCA em 12 meses (faixa de 90% de 0,7 a 1,7) e 1,6 em 24, com 6,9 pontos no atacado e 0,4 nos serviços. Com o dólar parado no nível de 24/12/2026, o salto de novembro soma +1,19 ponto ao IPCA de dez/2026 a nov/2027, e o dólar dos 12 meses, +0,94. O Focus para o IPCA de 2027 subiu 1,08 ponto desde setembro, e desde 2010 o dólar passado não previu o erro do Focus fora da amostra. Tudo isso está no [artigo do site](https://gabrielppires.com/artigos/repasse-do-dolar-e-o-focus/).

**O que o notebook faz.** Baixa do Banco Central a PTAX, o IPCA e seus grupos, o IPA-DI, o IC-Br e o IBC-Br, monta o dólar médio do mês e o índice de cada preço, estima uma regressão por horizonte de 1 a 24 meses com os controles do câmbio, das commodities, da inflação passada e do hiato da atividade, soma o efeito do dólar de cada mês de 2026 sobre o IPCA dos 12 meses seguintes e testa, fora da amostra, se o dólar passado prevê o erro do Focus.

```math
p_{t+k-1} - p_{t-1} = \alpha_k + \beta_k\,\Delta s_t + \sum_{j=1}^{3}\left(\gamma_{kj}\,\Delta s_{t-j} + \delta_{kj}\,\pi_{t-j}\right) + \sum_{j=0}^{2} \lambda_{kj}\,\Delta c_{t-j} + \phi_k\,h_{t-1} + \text{meses do ano} + \varepsilon_{t+k}
```

<p align="center"><img src="img/fig2_resposta.png" width="720" alt="Resposta acumulada a 10% de alta do dólar de 1 a 24 meses: o IPCA chega a 1,2 ponto percentual em 12 meses e 1,6 em 24, com faixa de 90%, os comercializáveis ficam acima de 2 pontos e os serviços abaixo de 1"></p>

| Passo | O que tem |
|---|---|
| 1. O dólar e o IPCA | a PTAX diária em pedidos de até dez anos, o dólar médio do mês, o índice de cada preço, as commodities em dólar e o hiato do IBC-Br pelo filtro HP só com o passado |
| 2. Projeções locais | uma regressão por horizonte, com erro-padrão de Newey e West, e a resposta do próprio dólar ao choque |
| 3. O tamanho do repasse | o efeito de 10% de dólar no IPCA e em sete grupos, antes e depois de 2011, numa janela móvel de dez anos e pelo estado da economia |
| 4. A conta de hoje | a resposta a um choque isolado e a contribuição do dólar de cada mês de 2026 ao IPCA de dez/2026 a nov/2027 |
| 5. A checagem | a revisão do Focus de 2027 contra o efeito estimado, o erro do Focus contra o dólar passado fora da amostra desde 2010 (Clark e West) e o IPCA de 12 meses com e sem o câmbio |
| Para mexer | atualizar o corte, trocar o dólar pela cesta, mudar o início da amostra, olhar o atacado e fazer o dólar voltar |

<p align="center"><img src="img/fig4_conta_de_hoje.png" width="720" alt="Contribuição do dólar de cada mês de 2026 ao IPCA de dezembro de 2026 a novembro de 2027: novembro soma +1,19 ponto, abril tira 0,28, e o total dos 12 meses é +0,94"></p>

**Os dados.** O notebook baixa as séries do SGS e as medianas do Focus pela API de expectativas do Banco Central e guarda tudo em `dados/` para não baixar de novo. Ele roda do começo ao fim em menos de um minuto e usa só numpy, pandas e matplotlib. Os cortes são `FIM_PTAX = 24/12/2026`, `FIM_IPCA = nov/2026` e `FIM_FOCUS = 18/12/2026`, e trocá-los refaz a conta com o dado mais novo.

<sub>Banco Central do Brasil: SGS (PTAX, IPCA e grupos do IBGE, IPA-DI da FGV, IC-Br e IBC-Br) e Focus (API Olinda). Conteúdo educacional, sem recomendação de investimento.</sub> · [voltar](../../README.md)
