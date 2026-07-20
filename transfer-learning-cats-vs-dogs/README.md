# Transfer Learning com MobileNetV2 — Cats vs Dogs

Projeto final do módulo **"Treinamento de Redes Neurais com Transfer Learning"** da [DIO](https://www.dio.me/).

## 📌 Descrição do Desafio

O projeto consiste em aplicar o método de **Transfer Learning** em uma rede de **Deep Learning**, na linguagem Python, no ambiente **Google Colab**.

Como referência, foi utilizado o exemplo de Transfer Learning com o dataset MNIST fornecido no material do curso. Neste repositório, o mesmo método é aplicado ao dataset **`cats_vs_dogs`** (classificação binária: gato vs. cachorro).

## 🎯 Objetivos de Aprendizagem

- Aplicar os conceitos de Transfer Learning em um ambiente prático;
- Documentar o processo técnico de forma clara e estruturada;
- Utilizar o GitHub como ferramenta para compartilhamento de documentação técnica.

## 🧠 Abordagem Técnica

1. **Dataset**: `cats_vs_dogs` (TensorFlow Datasets), dividido em 80% treino / 10% validação / 10% teste.
2. **Pré-processamento**: redimensionamento das imagens para 160x160 e normalização via `preprocess_input` do MobileNetV2.
3. **Data Augmentation**: flip horizontal e rotação leve aplicados apenas ao conjunto de treino.
4. **Modelo base**: `MobileNetV2` pré-treinado na ImageNet (`include_top=False`), usado como extrator de características.
5. **Cabeça de classificação**: `GlobalAveragePooling2D` → `Dropout` → `Dense(1)` (saída binária via `sigmoid`/logit).
6. **Treinamento em duas fases**:
   - **Feature Extraction**: modelo base congelado, apenas a cabeça é treinada.
   - **Fine-Tuning**: últimas camadas do MobileNetV2 descongeladas e treinadas com taxa de aprendizado reduzida.
7. **Avaliação**: acurácia/loss no conjunto de teste, curvas de treino/validação e visualização de previsões.

## 🛠️ Tecnologias Utilizadas

- Python 3
- TensorFlow / Keras
- TensorFlow Datasets
- Matplotlib / NumPy
- Google Colab

## 🚀 Como Executar

1. Abra o notebook [`transfer_learning_cats_vs_dogs.ipynb`](./transfer_learning_cats_vs_dogs.ipynb) no [Google Colab](https://colab.research.google.com/).
2. Ative a GPU: **Ambiente de execução → Alterar tipo de ambiente de execução → GPU**.
3. Execute as células em ordem, de cima para baixo.
4. As imagens geradas (amostras do dataset, curvas de treino e previsões) são salvas automaticamente na pasta `images/`.
5. Ao final, o modelo treinado é salvo como `modelo_transfer_learning_cats_vs_dogs.keras`.

> 💡 Observação: o dataset pode ser substituído por uma base própria de duas classes (ex.: fotos pessoais, de animais, de objetos), conforme sugerido no desafio.

## 📁 Estrutura do Repositório

```
.
├── transfer_learning_cats_vs_dogs.ipynb   # Notebook principal do projeto
├── README.md                              # Este arquivo
└── images/                                # Capturas de tela e gráficos gerados durante a execução
```

## 📊 Resultados

> Preencher após executar o notebook no Colab:
> - Acurácia final no conjunto de teste:
> - Loss final no conjunto de teste:
> - Observações sobre overfitting, tempo de treino e comportamento do fine-tuning:

## 📚 Referências

- [TensorFlow — Transfer Learning and Fine-Tuning](https://www.tensorflow.org/tutorials/images/transfer_learning)
- [TensorFlow Datasets — cats_vs_dogs](https://www.tensorflow.org/datasets/catalog/cats_vs_dogs)
- [Keras Applications — MobileNetV2](https://keras.io/api/applications/mobilenet/)
- [DIO — Treinamento de Redes Neurais com Transfer Learning](https://web.dio.me/lab/treinamento-de-redes-neurais-com-transfer-learning/learning/488fffcd-b516-4654-ba32-474459d07103)
