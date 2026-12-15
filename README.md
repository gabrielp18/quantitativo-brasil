<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-escuro.svg">
    <img src="assets/banner.svg" alt="Quantitativo Brasil: notebooks dos posts sobre crédito, juros e liquidez" width="760">
  </picture>
</p>

<p align="center">
  <b>O código por trás dos meus posts sobre crédito privado, renda fixa e risco no Brasil.</b><br>
  Cada post ganha um artigo completo no site e um notebook aqui, com a conta aberta do começo ao fim.
</p>

<p align="center">
  <a href="https://credieco.gabrielppires.com/"><img alt="site" src="https://img.shields.io/badge/site-Gabriel%20Pires-1E56B8?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/gabrielpires1995/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Gabriel%20Pires-1B2A4A?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://www.instagram.com/gabrielp.piress/"><img alt="Instagram" src="https://img.shields.io/badge/Instagram-%40gabrielp.piress-C2401F?style=flat-square&logo=instagram&logoColor=white"></a>
  <img alt="Python" src="https://img.shields.io/badge/python-3.10%2B-1B2A4A?style=flat-square&logo=python&logoColor=white">
  <img alt="dados sintéticos e públicos" src="https://img.shields.io/badge/dados-sint%C3%A9ticos%20e%20p%C3%BAblicos-8A94A6?style=flat-square">
  <a href="LICENSE"><img alt="licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-8A94A6?style=flat-square"></a>
</p>

---

## Os notebooks

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="posts/01-perda-na-cota-senior-de-fidc/"><img src="posts/01-perda-na-cota-senior-de-fidc/img/fig3_faixa_subordinacao.png" alt="Chance de perda da cota sênior por faixa de subordinação"></a>
      <p><b>01 · Perda na cota sênior de FIDC</b><br><sub>08/12/2026 · crédito privado</sub></p>
      <p>A júnior perdeu como nunca, então a sênior está em perigo? Um mercado de FIDCs com cascata de pagamentos, a regra que conta a perda na sênior e um modelo de seis meses testado fora da amostra.</p>
    </td>
    <td width="50%" valign="top">
      <a href="posts/02-percentual-do-cdi-contra-cdi-mais/"><img src="posts/02-percentual-do-cdi-contra-cdi-mais/img/fig1_grade.png" alt="Grade de equivalência entre % do CDI e CDI+"></a>
      <p><b>02 · % do CDI contra CDI+</b><br><sub>10/12/2026 · juros</sub></p>
      <p>110% do CDI e CDI + 1,29% são a mesma coisa? Só com o juro parado. A conversão exata, a regra de bolso, um ciclo de juro dia a dia e cinco mil ciclos simulados.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="posts/03-lcrs-regua-de-liquidez/"><img src="posts/03-lcrs-regua-de-liquidez/img/fig1_lcrs_por_grupo.png" alt="LCRS de cada instituição sintética por grupo"></a>
      <p><b>03 · LCRS, a régua de liquidez</b><br><sub>12/12/2026 · liquidez bancária</sub></p>
      <p>O banco do seu CDB aguenta uma semana de resgates? A régua do Banco Central montada conta a conta, o peso do CDB de plataforma e a razão que você calcula sozinho.</p>
    </td>
    <td width="50%" valign="top">
      <a href="posts/04-regua-da-previc/"><img src="posts/04-regua-da-previc/img/fig2_gabarito_2026.png" alt="Tabela de 2026 da PREVIC contra a conta feita com dado público"></a>
      <p><b>04 · A taxa parâmetro da PREVIC de 2027</b><br><sub>17/12/2026 · previdência e ALM · dado real</sub></p>
      <p>A taxa parâmetro de abril já pode ser calculada hoje. Cinco passos, dos negócios de NTN-B no Selic à duração regulatória do passivo, conferidos contra a tabela de 2026.</p>
    </td>
  </tr>
</table>

| Post | O que o notebook faz | Abrir |
|---|---|---|
| **01 · Perda na cota sênior de FIDC**<br><sub>08/12/2026</sub> | Gera cerca de 3.200 FIDCs com cota sênior e júnior, aplica a regra de contagem com e sem a confirmação pela júnior, mede a chance de perda por faixa de subordinação, ajusta uma logística com penalidade L2 escrita em numpy, testa fora da amostra ano a ano com AUC e bootstrap por fundo e encolhe o histórico do administrador para a média do mercado | [notebook](posts/01-perda-na-cota-senior-de-fidc/perda_na_cota_senior_de_fidc.ipynb) · [Colab](https://colab.research.google.com/github/gabrielp18/quantitativo-brasil/blob/main/posts/01-perda-na-cota-senior-de-fidc/perda_na_cota_senior_de_fidc.ipynb) · [artigo](https://credieco.gabrielppires.com/artigos/perda-na-cota-senior-de-fidc/) |
| **02 · % do CDI contra CDI+**<br><sub>10/12/2026</sub> | Converte uma cotação na outra pela fórmula exata e pela aproximação logarítmica, monta a grade de 6% a 15% de CDI, carrega R\$ 1 milhão em cada papel num ciclo de juro dia a dia, simula cinco mil ciclos do Copom e mede o efeito do nível do juro no preço do papel | [notebook](posts/02-percentual-do-cdi-contra-cdi-mais/percentual_do_cdi_contra_cdi_mais.ipynb) · [Colab](https://colab.research.google.com/github/gabrielp18/quantitativo-brasil/blob/main/posts/02-percentual-do-cdi-contra-cdi-mais/percentual_do_cdi_contra_cdi_mais.ipynb) · [artigo](https://credieco.gabrielppires.com/artigos/percentual-do-cdi-contra-cdi-mais/) |
| **03 · LCRS, a régua de liquidez**<br><sub>12/12/2026</sub> | Monta o balanço de 216 instituições sintéticas, aplica o LCRS da Resolução BCB 614 com os três cenários de hipótese, abre a conta de cada grupo, mede o peso do artigo 14 sobre o CDB de plataforma, testa a sensibilidade à parte da renda fixa em título público e confere a razão simples que o investidor pode calcular | [notebook](posts/03-lcrs-regua-de-liquidez/lcrs_regua_de_liquidez.ipynb) · [Colab](https://colab.research.google.com/github/gabrielp18/quantitativo-brasil/blob/main/posts/03-lcrs-regua-de-liquidez/lcrs_regua_de_liquidez.ipynb) · [artigo](https://credieco.gabrielppires.com/artigos/lcrs-regua-de-liquidez-bancos-medios/) |
| **04 · A taxa parâmetro da PREVIC de 2027**<br><sub>17/12/2026</sub> | Baixa os negócios de NTN-B do Selic, calcula a taxa de cada negócio pelo fluxo do título, ajusta uma curva de Svensson a cada pregão, tira a média de cinco anos da PREVIC e confere contra a tabela de 2026, projeta a taxa parâmetro de 2027 com a curva de hoje e mede a duração regulatória do passivo de um plano BD | [notebook](posts/04-regua-da-previc/regua_da_previc.ipynb) · [Colab](https://colab.research.google.com/github/gabrielp18/quantitativo-brasil/blob/main/posts/04-regua-da-previc/regua_da_previc.ipynb) · [artigo](https://credieco.gabrielppires.com/artigos/regua-da-previc-sobe-em-2027/) |

## Dado sintético e dado público

O notebook 04 usa dado real, porque tudo o que ele precisa é público e aberto: os negócios de título público que o Banco Central publica no Selic, a série do IPCA no SGS e as tabelas que a PREVIC publica em portaria. Ele baixa os arquivos na primeira execução e confere o resultado contra a tabela publicada, de modo que o leitor vê a conta bater com o número oficial.

Os notebooks 01 a 03 usam dado sintético. Os artigos deles usam dado real, do Informe Mensal de FIDC da CVM, do CDI diário e do balancete que o Banco Central publica, mas parte desses dados pede download manual e parte tem regras de uso que não deixam redistribuir. Nos notebooks troquei o dado por um gerador que imita a mecânica de cada problema, e isso traz duas vantagens, porque o notebook roda em qualquer lugar sem baixar nada e porque dá para ver o método funcionar num mundo em que eu sei qual é a resposta certa.

O preço dessa escolha é que os números daqui não são os do artigo e não dizem nada sobre o mercado, já que as relações que aparecem estão no gerador por construção, e por isso cada notebook avisa isso logo no topo e aponta para o artigo, onde estão os resultados com dado real.

## Como rodar

O jeito mais rápido é abrir o notebook no Colab pelo link da tabela, que já roda tudo no navegador. Para rodar na sua máquina, basta clonar o repositório e instalar as dependências.

```bash
git clone https://github.com/gabrielp18/quantitativo-brasil.git
cd quantitativo-brasil
pip install -r requirements.txt
jupyter lab
```

Os notebooks só usam numpy, pandas e matplotlib, sem biblioteca de aprendizado de máquina. A regressão logística, a AUC, o bootstrap e a curva de Svensson estão escritos à mão em poucas linhas, para que a conta fique à vista de quem lê. Cada um roda do começo ao fim em menos de dois minutos e grava os gráficos na pasta `img/` ao lado.

## Como cada notebook é escrito

Todos seguem o roteiro do artigo, começando pela pergunta do post e pela fórmula, passando pelo gerador sintético e pelo método passo a passo, e terminando numa seção **Para mexer**, com os experimentos que valem a pena para quem quer entender a conta por dentro, como dobrar a frequência das perdas, trocar o ciclo do Copom ou montar o balanço de um banco que você conhece.

```
quantitativo-brasil/
├── assets/                                   banner do README
└── posts/
    ├── 01-perda-na-cota-senior-de-fidc/
    │   ├── perda_na_cota_senior_de_fidc.ipynb
    │   ├── README.md
    │   └── img/                              gráficos gerados pelo notebook
    ├── 02-percentual-do-cdi-contra-cdi-mais/
    ├── 03-lcrs-regua-de-liquidez/
    └── 04-regua-da-previc/
        └── dados/                            tabelas da PREVIC (o resto é baixado do Banco Central)
```

## Aviso

Conteúdo educacional. Nada aqui é recomendação de compra ou venda de cotas de FIDC, debêntures, CDBs, títulos públicos ou qualquer outro investimento, e nenhuma instituição ou fundo dos notebooks 01 a 03 existe. Se um dia o gráfico desmentir o texto, eu corrijo o texto.

## Licença

O código está sob a [licença MIT](LICENSE). Pode copiar, adaptar e usar no seu trabalho, e se citar, um link para o artigo ajuda quem chega depois a achar a conta com dado real.

<p align="center"><sub>Feito por <a href="https://credieco.gabrielppires.com/">Gabriel Pires</a> · crédito privado, renda fixa e risco</sub></p>
