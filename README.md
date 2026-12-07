# Análise Exploratória de Dados: Morfologia de Pinguins do Arquipélago Palmer

## Apresentação

Projeto de Análise Exploratória de Dados (EDA) desenvolvido em Python, cobrindo desde a escolha e a validação da base até a interpretação dos resultados, com estatística descritiva, visualizações e teste de hipótese. Todo o trabalho está no notebook `notebooks/analise_exploratoria.ipynb`, escrito em português, com código comentado e explicações em Markdown.

## Objetivo

Investigar as medidas corporais de três espécies de pinguins da Antártica (Adelie, Chinstrap e Gentoo) e responder a três perguntas, uma delas por meio de um teste de hipótese que compara dois grupos.

## Integrantes

| Nome | Atividades |
|---|---|
| _preencher_ | _preencher_ |
| _preencher_ | _preencher_ |
| _preencher_ | _preencher_ |

## Base de dados

- **Nome:** Palmer Archipelago (Antarctica) Penguin Data (`penguins.csv`)
- **Fonte:** Dr. Kristen Gorman e Palmer Station LTER (Long Term Ecological Research), Antártica. Publicação de origem: Gorman KB, Williams TD, Fraser WR (2014), *Ecological sexual dimorphism and environmental variability within a community of Antarctic penguins (genus Pygoscelis)*, PLoS ONE 9(3): e90081.
- **Acesso ao CSV:** <https://github.com/allisonhorst/palmerpenguins> (arquivo `inst/extdata/penguins.csv`). Documentação: <https://allisonhorst.github.io/palmerpenguins/>. Licença CC0.
- **Tamanho:** 344 registros e 8 colunas (espécie, ilha, comprimento e profundidade do bico, comprimento da nadadeira, massa corporal, sexo e ano).
- O arquivo em `dados/base_original.csv` permanece intacto. O notebook confere isso ao final comparando o hash MD5 antes e depois da análise.

## Perguntas investigadas

1. As três espécies diferem nas medidas corporais, e quais medidas as distinguem melhor?
2. Como as medidas corporais se relacionam entre si, e essas relações se mantêm dentro de cada espécie?
3. **(Teste de hipótese)** Entre os pinguins Adelie, machos e fêmeas têm massa corporal média diferente?

## Bibliotecas utilizadas

Pandas, NumPy, Matplotlib, Seaborn e SciPy (mais Jupyter para executar o notebook).

## Estrutura do repositório

```
projeto-analise-exploratoria/
├── dados/
│   └── base_original.csv
├── notebooks/
│   └── analise_exploratoria.ipynb
├── README.md
└── requirements.txt
```

## Principais resultados

- **Preparação:** 2 registros sem nenhuma medida foram removidos; 9 registros sem sexo foram mantidos nas análises que não dependem do sexo. Não havia duplicados. Os poucos valores extremos (no máximo 2 por variável, por espécie) foram mantidos por serem plausíveis.
- **Pergunta 1:** o teste de Kruskal-Wallis rejeitou a igualdade entre espécies nas quatro medidas (todos os valores-p abaixo de 10⁻⁴⁷). Gentoo é a mais distinta (mediana de massa de cerca de 5.000 g contra cerca de 3.700 g). Adelie e Chinstrap não diferem em massa nem em profundidade do bico, mas diferem em comprimento do bico e da nadadeira.
- **Pergunta 2:** nadadeira e massa têm correlação de Pearson de 0,87 (R² = 0,76; cerca de 50 g por mm de nadadeira). Comprimento e profundidade do bico têm correlação geral negativa (r = −0,24), mas positiva dentro de cada espécie (0,39 a 0,65), um caso de paradoxo de Simpson.
- **Pergunta 3:** teste t de Welch com H0: μ_machos = μ_fêmeas, α = 0,05. Machos Adelie: 4.043 g em média; fêmeas: 3.369 g. t = 13,13; gl ≈ 135,7; valor-p ≈ 6,4 × 10⁻²⁶; diferença de 675 g (IC 95%: 573 a 776 g); d de Cohen ≈ 2,17. Rejeita-se H0. Os testes de Student e de Mann-Whitney confirmam a decisão.

## Conclusões

As espécies são morfologicamente distintas, e ignorar a espécie pode levar a conclusões enganosas. Há dimorfismo sexual marcante em massa corporal na espécie Adelie, e também nas outras duas espécies na análise complementar. Limitações: espécie e ilha estão fortemente confundidas, a seleção dos indivíduos não está descrita, o período é curto (2007 a 2009) e a região é única. Os resultados descrevem associações e não mecanismos.

## Instruções para instalação e execução

```bash
# 1. Clonar o repositório e entrar na pasta
git clone <url-do-repositorio>
cd projeto-analise-exploratoria

# 2. (Opcional) criar e ativar um ambiente virtual
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Instalar as dependências
pip install -r requirements.txt

# 4. Abrir o notebook
cd notebooks
jupyter notebook analise_exploratoria.ipynb
```

Execute todas as células em ordem (*Kernel > Restart & Run All*). O notebook usa o caminho relativo `../dados/base_original.csv`, por isso deve ser aberto a partir da pasta `notebooks/`.
