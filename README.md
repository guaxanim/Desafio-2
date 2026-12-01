# Desafio 02 — Análise exploratória de vendas com Python

[![Abrir notebook no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)]([https://google.com](https://colab.research.google.com/github/guaxanim/Desafio-2/blob/main/analise_vendas_ecommerce.ipynb)))]


## Integrantes da equipe

- Eduarda Cristina Sousa Araujo
- Isaac Farias de Oliveira
- Thiago Pereira Diniz

## Tema e base de dados

Análise de pedidos de uma **loja virtual fictícia**, simulados para o ano de 2025. Optamos por esse tema porque os dados permitem analisar volume operacional, faturamento por categoria e promoções.

> **Importante:** os dados são inteiramente fictícios/sintéticos e não descrevem operações de uma loja real. A base original (`dados/pedidos_loja_original.csv`) foi preservada sem alterações.

A base original possui **1.508 registros e 9 colunas**. Após a limpeza, restaram **1.485 pedidos válidos**: removemos 8 pedidos duplicados, 12 registros sem categoria e 3 registros com preço inválido.

## Perguntas investigadas

1. **Quais dias da semana têm mais pedidos?** — Orientar escala de atendimento e logística.
2. **Quais categorias de produto geram maior faturamento?** — Apoiar decisões de estoque.
3. **O valor final médio dos pedidos com cupom é diferente dos pedidos sem cupom?** — Examinar padrões de compras promocionais com teste estatístico.

## Resultados principais

| Indicador | Resultado |
| --- | ---: |
| Pedidos válidos | 1.485 |
| Dia de maior movimento | Sábado (308 pedidos) |
| Pedidos de sexta a domingo | 53,0% dos pedidos |
| Categoria líder em receita de produtos | Eletrônicos (aprox. R$ 131.985) |
| Ticket final médio com cupom | R$ 186,31 |
| Ticket final médio sem cupom | R$ 220,78 |
| Diferença das médias (com menos sem cupom) | -R$ 34,47 |
| Teste t de Welch bicaudal | valor-p = 0,001059 |
| Intervalo de confiança da diferença (95%) | -R$ 55,08 a -R$ 13,86 |

**Conclusão do teste:** rejeitamos a hipótese de médias iguais para o conjunto simulado, ao nível de 5%. **Não é possível atribuir causalmente a diferença ao uso do cupom**. O valor final já sofre o desconto, e outros fatores podem diferir entre os grupos.

### Principais recomendações

- Ajustar escala de pessoal e logística para os dias de maior movimento, especialmente sábado.
- Monitorar estoque de eletrônicos, sem confundir faturamento com lucro (custos não estão disponíveis).
- Analisar margem, conversão e cesta antes de interpretar cupons como benéficos ou prejudiciais; para estabelecer impacto causal, realizar um experimento controlado.

## Estatística e gráficos

O notebook apresenta contagens e agrupamentos, média, mediana, desvio-padrão, distribuição de valores, gráficos de barras e boxplot. A terceira pergunta inclui hipóteses nula e alternativa, teste t de Welch, valor-p, intervalo de confiança de 95% e análise complementar de Mann–Whitney.

## Arquivos

```text
desafio_python_analise/
├── README.md
├── analise_vendas_ecommerce.ipynb
├── requirements.txt
├── .gitignore
└── dados/
    └── pedidos_loja_original.csv
```

## Como executar

Requisitos: Python 3.10 ou superior. Na pasta raiz do projeto:

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Abra `analise_vendas_ecommerce.ipynb` e selecione **Kernel → Restart Kernel and Run All Cells** (ou equivalente em português).

O código lê o CSV por **caminho relativo**, como pedido no desafio:

```python
pd.read_csv('dados/pedidos_loja_original.csv', encoding='utf-8-sig')
```

**Google Colab:** envie o notebook e a pasta `dados/` para a mesma estrutura no ambiente do Colab, mantendo `dados/pedidos_loja_original.csv` em relação ao diretório de execução. Como alternativa, use a execução local descrita acima.

O notebook foi executado integralmente e inclui as saídas geradas. Depois de editar, execute todas as células novamente antes de submeter.

## Reflexão da equipe

Python facilitou a detecção de duplicados, limpeza reproduzível de registros, agrupamentos e a aplicação de testes estatísticos de forma auditável. Essas operações seriam mais trabalhosas de manter em planilhas conforme os dados crescem.

**Divisão real do trabalho:** 
- Eduarda Cristina Sousa Araujo ficou responsável pela limpeza e preparação dos dados; 
- Isaac Farias de Oliveira desenvolveu as análises estatísticas e os gráficos;
- Thiago Pereira Diniz realizou a revisão dos testes e a redação da documentação.

## Limitações

Dados simulados de apenas um ano, sem dados de clientes ou custos, com possíveis diferenças entre categorias e pedidos. A unidade de análise é o pedido e a independência foi presumida. Resultados descrevem o cenário fictício e não podem ser generalizados a negócios reais.
