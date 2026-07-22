# Redução de Dimensionalidade em Imagens para Redes Neurais

Desafio de projeto do módulo **"Redução de Dimensionalidade em Imagens para Redes Neurais"** da [DIO](https://www.dio.me/).

## Descrição do Desafio

Seguindo o exemplo do algoritmo de binarização apresentado em aula, o projeto implementa em Python a conversão de uma imagem colorida para níveis de cinza (0 a 255) e, em seguida, para uma imagem binarizada (apenas 0 e 255 — preto e branco).

## Por que isso é uma redução de dimensionalidade?

- Uma imagem colorida (RGB) armazena 3 valores por pixel (um para cada canal: vermelho, verde e azul), com shape `(altura, largura, 3)`.
- Ao converter para escala de cinza, cada pixel passa a ter apenas 1 valor (intensidade de luminância), reduzindo o shape para `(altura, largura)`.
- Ao binarizar a imagem em cinza, cada pixel passa a assumir apenas 2 valores possíveis (0 ou 255), reduzindo ainda mais a quantidade de informação por pixel.

Essa redução é útil em redes neurais e visão computacional porque diminui a quantidade de dados de entrada, podendo acelerar o treinamento, reduzir o número de parâmetros da primeira camada e simplificar tarefas como detecção de bordas, OCR e segmentação binária — ao custo de perder informação de cor.

## Abordagem Técnica

1. **Geração da imagem de entrada**: uma imagem colorida sintética (320x320) é gerada programaticamente com Pillow (degradê, blocos de cores e formas geométricas), evitando dependência de download externo.
2. **Conversão para escala de cinza**: implementada manualmente com NumPy, usando a fórmula de luminância ponderada (padrão ITU-R BT.601): `cinza = 0.299*R + 0.587*G + 0.114*B`.
3. **Binarização**: aplicação de um limiar (threshold) sobre a imagem em cinza. O limiar é calculado de forma adaptativa como a média dos tons de cinza da própria imagem, e todo pixel acima dele vira branco (255) e abaixo vira preto (0).
4. **Visualização**: comparação lado a lado das três imagens (original, cinza, binária) com Matplotlib.

## Tecnologias Utilizadas

- Python 3
- NumPy
- Pillow (PIL)
- Matplotlib

## Como Executar

1. Abra o notebook [`reducao_dimensionalidade_imagens.ipynb`](./reducao_dimensionalidade_imagens.ipynb) no Jupyter ou no [Google Colab](https://colab.research.google.com/).
2. Execute as células em ordem, de cima para baixo (não é necessário GPU).
3. As imagens geradas (original, cinza, binária e comparação) são salvas automaticamente na pasta `images/`.

> Para usar uma foto própria em vez da imagem sintética, basta substituir a célula de geração da imagem por `Image.open('sua_imagem.jpg')`.

## Estrutura do Repositório

```
.
├── reducao_dimensionalidade_imagens.ipynb   # Notebook principal do projeto
├── README.md                                # Este arquivo
└── images/                                  # Imagens geradas durante a execução
```

## Resultados

O notebook foi executado por completo, com uma imagem sintética de entrada de 320x320 pixels.

- **Imagem original**: shape `(320, 320, 3)` — 307.200 valores armazenados (3 canais por pixel).
- **Imagem em cinza**: shape `(320, 320)` — 102.400 valores armazenados (1 canal por pixel), com tons variando entre 10 e 250, e 138 níveis de cinza distintos presentes na imagem.
- **Imagem binarizada**: shape `(320, 320)`, com apenas 2 valores possíveis (0 e 255). O limiar (threshold) adaptativo calculado automaticamente (média da imagem em cinza) foi de **134,15**.
- **Redução na quantidade de valores armazenados** entre a imagem original e a imagem em cinza: **66,7%** (de 3 canais para 1 canal por pixel).
- Nenhum erro de execução foi encontrado; todas as etapas (geração da imagem, conversão para cinza, binarização e visualização comparativa) rodaram corretamente.

## Referências

- [DIO — Redução de Dimensionalidade em Imagens para Redes Neurais](https://web.dio.me/lab/desafio-de-projeto-reducao-de-dimensionalidade-em-imagens-para-redes-neurais/learning/2ab47376-507c-416f-8eee-07e6dd1d696e)
- [ITU-R BT.601 — Luma coefficients](https://en.wikipedia.org/wiki/Rec._601)
- [Thresholding (image processing)](<https://en.wikipedia.org/wiki/Thresholding_(image_processing)>)
