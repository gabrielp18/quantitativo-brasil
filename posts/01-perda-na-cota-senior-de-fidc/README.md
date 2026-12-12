# 01 · Perda na cota sênior de FIDC

<sub>Post de 08/12/2026 no LinkedIn · crédito privado</sub>

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabrielp18/quantitativo-brasil/blob/main/posts/01-perda-na-cota-senior-de-fidc/perda_na_cota_senior_de_fidc.ipynb)

**A pergunta do post.** Você tem cota sênior de FIDC e leu que a subordinada teve o pior ano da série. A proteção que você comprou ainda está de pé?

**O que eu medi no artigo.** Com o informe da CVM de 2.085 fundos, a perda na subordinada mais que dobrou desde 2021 enquanto a da sênior caiu, e a proteção quase só falha quando a júnior está abaixo de 5% do patrimônio. A resposta completa, com o dado real, está no [artigo do site](https://credieco.gabrielppires.com/artigos/perda-na-cota-senior-de-fidc/).

**O que o notebook faz.** Refaz cada passo da conta num mercado de FIDCs inventado, em que eu controlo as regras e por isso sei a resposta certa.

<p align="center"><img src="img/fig1_cascata.png" width="720" alt="Um fundo sintético em que a júnior absorve as perdas até zerar e a sênior passa a perder"></p>

| Seção | O que tem |
|---|---|
| 1. Um mercado inventado | gerador de fundos com administrador, tipo de carteira, perda contínua e em saltos, cascata de pagamentos e duas imperfeições do informe |
| 2. A cascata num fundo só | a júnior encolhendo a cada perda até a sênior começar a perder |
| 3. Como contar a perda | a regra $E_{f,t}$ com e sem a confirmação pela júnior, e o que cada filtro tira da conta |
| 4. Onde a proteção falha | chance de perda em um ano por faixa de subordinação, passagem da júnior para a sênior e tamanho da queda |
| 5. O informe de um mês | logística com L2 escrita em numpy, teste fora da amostra ano a ano, AUC com bootstrap por fundo e captura no decil de topo |
| 6. O administrador | o encolhimento do histórico para a média do mercado, com $k = 240$ fundo-meses |
| 7. Para mexer | os experimentos que valem a pena |

<p align="center"><img src="img/fig4_auc_por_ano.png" width="720" alt="AUC fora da amostra por ano do modelo completo, da volatilidade da subordinada, da subordinação e do Texas"></p>

<sub>Dados sintéticos. Conteúdo educacional, sem recomendação de investimento.</sub> · [voltar](../../README.md)
