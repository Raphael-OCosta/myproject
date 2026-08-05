# Cálculo de Métricas de Avaliação de Aprendizado

Desafio de projeto do módulo **"Cálculo de Métricas de Avaliação de Aprendizado"** da [DIO](https://www.dio.me/).

## Descrição do Desafio

Implementação em Python das principais métricas para avaliação de modelos de classificação: acurácia, sensibilidade (recall), especificidade, precisão e F-score. Os valores de VP, VN, FP e FN foram escolhidos livremente, a partir de uma matriz de confusão hipotética, conforme orientado no desafio.

## Fórmulas Utilizadas

| Métrica | Fórmula |
|---|---|
| Sensibilidade | VP / (VP + FN) |
| Especificidade | VN / (FP + VN) |
| Acurácia | (VP + VN) / N |
| Precisão | VP / (VP + FP) |
| F-score | 2 x (P x S) / (P + S) |

Onde: **VP** = verdadeiros positivos, **FN** = falsos negativos, **FP** = falsos positivos, **VN** = verdadeiros negativos, **P** = precisão, **S** = sensibilidade, **N** = total de elementos.

## Abordagem Técnica

1. **Cenário escolhido**: um classificador binário para diagnóstico de uma doença (1 = tem a doença, 0 = não tem), avaliado sobre 100 pacientes.
2. **Matriz de confusão** definida livremente: VP=50, VN=35, FP=10, FN=5.
3. **Implementação**: cada métrica foi escrita como uma função Python independente (`sensibilidade`, `especificidade`, `acuracia`, `precisao`, `f_score`), seguindo exatamente as fórmulas da tabela acima.
4. **Visualização**: a matriz de confusão e os valores finais das métricas foram plotados com Matplotlib.

## Tecnologias Utilizadas

- Python 3
- NumPy
- Matplotlib

## Como Executar

1. Abra o notebook [`calculo_metricas_avaliacao.ipynb`](./calculo_metricas_avaliacao.ipynb) no Jupyter ou no [Google Colab](https://colab.research.google.com/).
2. Execute as células em ordem, de cima para baixo (não é necessário GPU).
3. Para testar outro cenário, basta alterar os valores de `VP`, `VN`, `FP` e `FN` na primeira célula de código.

## Estrutura do Repositório

```
.
├── calculo_metricas_avaliacao.ipynb   # Notebook principal do projeto
├── README.md                          # Este arquivo
└── images/                            # Imagens geradas durante a execução
```

## Resultados

Com a matriz de confusão escolhida (VP=50, VN=35, FP=10, FN=5, N=100), os resultados obtidos foram:

- **Sensibilidade (recall)**: 0,9091 (90,91%)
- **Especificidade**: 0,7778 (77,78%)
- **Acurácia**: 0,8500 (85,00%)
- **Precisão**: 0,8333 (83,33%)
- **F-score**: 0,8696 (86,96%)

**Interpretação**: o modelo hipotético identifica corretamente a grande maioria dos casos positivos reais (sensibilidade alta, poucos falsos negativos), mas tem uma especificidade um pouco menor, indicando uma proporção relativamente maior de falsos positivos. A acurácia geral de 85% é boa, mas, isoladamente, pode mascarar desequilíbrios entre as classes — por isso a importância de analisá-la junto às demais métricas. O F-score de 0,87 reflete um equilíbrio razoável entre precisão e sensibilidade.

## Referências

- [DIO — Cálculo de Métricas de Avaliação de Aprendizado](https://web.dio.me/lab/calculo-de-metricas-de-avaliacao-de-aprendizado/learning/8c981faa-c9db-4a02-bad0-87035e170684)
- [Confusion matrix — Wikipedia](https://en.wikipedia.org/wiki/Confusion_matrix)
- [Precision and recall — Wikipedia](https://en.wikipedia.org/wiki/Precision_and_recall)
