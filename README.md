# Aula 4 — Bag of Words (BoW) e Classificação de Texto

## Objetivo da aula

Aplicar a técnica **Bag of Words (BoW)** para converter textos em representações numéricas e utilizar modelos de Machine Learning clássicos para classificação de documentos.

## Conteúdo do repositório

| Arquivo | Descrição |
|---------|-----------|
| `exercicio1.ipynb` a `exercicio4.ipynb` | Exercícios individuais de BoW |
| `exercicios_bag_of_words_1_a_4.ipynb` | Consolidado dos exercícios 1 a 4 |
| `classificador.ipynb` | Classificador de texto com BoW |
| `bow.py` | Script auxiliar de Bag of Words |

## O que foi aprendido

- Conceito de **Bag of Words**: contagem de frequência ignorando ordem das palavras
- Vetorização de textos com `CountVectorizer` (scikit-learn)
- Representação de documentos como matrizes numéricas
- **Classificação de textos** com algoritmos clássicos (ex.: Naive Bayes, Regressão Logística)
- Limitações do BoW: perda de contexto e ordem sintática

## Dependências

```bash
pip install scikit-learn pandas numpy
```

## Como executar

1. Abra `exercicios_bag_of_words_1_a_4.ipynb` ou os exercícios individuais.
2. Execute `classificador.ipynb` para ver a aplicação completa em classificação.
3. O script `bow.py` pode ser executado com `python bow.py`.

## Aplicações

- Classificação de e-mails (spam/não spam)
- Análise de sentimentos básica
- Agrupamento de documentos por similaridade de vocabulário
