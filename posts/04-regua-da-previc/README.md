# 04 · A taxa parâmetro da PREVIC de 2027

<sub>Post de 17/12/2026 no LinkedIn · previdência complementar e ALM · **dado real**</sub>

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabrielp18/quantitativo-brasil/blob/main/posts/04-regua-da-previc/regua_da_previc.ipynb)

**A pergunta do post.** Dá para calcular hoje a taxa de juros parâmetro que a PREVIC publica em abril, a que limita a taxa de desconto de um plano de benefício definido?

**O que eu medi no artigo.** A taxa parâmetro é a média de cinco anos da curva de juro real da NTN-B, e em dezembro de 2026 mais de 93% da janela de 2027 já tinha passado. Refiz as tabelas de 2019 a 2026 com a curva pública, testei a projeção fora da amostra e medi o descasamento entre o ativo a mercado e o passivo pela taxa parâmetro. Tudo isso está no [artigo do site](https://credieco.gabrielppires.com/artigos/regua-da-previc-sobe-em-2027/).

**O que o notebook faz.** A conta em cinco passos, com o dado que o Banco Central publica, conferida contra a tabela que a PREVIC publicou em 2026. Diferente dos outros notebooks do repositório, aqui nada é sintético.

```math
\text{taxa parâmetro}_{2027} = f \cdot \bar z_{\text{obs}} + (1-f)\, z_{\text{hoje}} \qquad D_{\text{regulatória}} = D\,(1-f)
```

<p align="center"><img src="img/fig2_gabarito_2026.png" width="720" alt="Tabela de 2026 publicada pela PREVIC contra a conta feita com os negócios de NTN-B do Selic, com o erro de cada prazo em pontos-base"></p>

| Passo | O que tem |
|---|---|
| 1. Os negócios | os arquivos mensais do Selic, só com negócios entre grupos diferentes, e o detalhe da data de liquidação |
| 2. Do preço à taxa | o calendário pela Páscoa, o VNA do dia e a taxa de cada negócio pelo método de Newton |
| 3. A curva do dia | a Svensson ajustada aos preços de cada pregão, com o erro de cada título contra a curva |
| 4. A média de cinco anos | a janela da PREVIC e a conferência contra a tabela de 2026 |
| 5. Projetar 2027 | a taxa parâmetro com a curva de hoje, os choques de juro e a duração regulatória de um plano de 12 anos |
| Para mexer | atualizar a data, mudar a duração, conferir 2025 e projetar 2028 |

<p align="center"><img src="img/fig4_choque_ano_a_ano.png" width="720" alt="Variação do ativo em NTN-B e do passivo descontado pela taxa parâmetro, tabela a tabela, depois de um choque de 200 pontos-base para baixo no juro real"></p>

**Os dados.** O notebook baixa uns setenta arquivos pequenos das negociações do Selic e a série 433 do SGS (IPCA), e guarda tudo em `dados/` para não baixar de novo. As tabelas publicadas pela PREVIC de 2019 a 2026 vêm junto, em `dados/previc_tabelas.csv`, tiradas das portarias anuais e, para 2026, da Orientação MPS nº 3/2026.

<sub>Banco Central: negociações de títulos federais no Selic e SGS. PREVIC: portarias da taxa de juros parâmetro. Norma: Resolução CNPC nº 30/2018 e Resolução PREVIC nº 23/2023, art. 50. Conteúdo educacional, sem recomendação de investimento.</sub> · [voltar](../../README.md)
