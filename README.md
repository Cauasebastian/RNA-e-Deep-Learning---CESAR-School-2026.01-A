# RNA e Deep Learning — CESAR School 2026.01-A

Repositório das atividades e do trabalho final da disciplina de Redes Neurais Artificiais e Deep Learning.

## Trabalho Final

**Classificação de dígitos manuscritos com uma MLP em PyTorch**

O notebook [`Trabalho Final/trabalho_final_digits_mlp.ipynb`](Trabalho%20Final/trabalho_final_digits_mlp.ipynb) desenvolve um classificador para o dataset **Digits**, disponibilizado pelo scikit-learn. O conjunto contém 1.797 imagens em escala de cinza, com resolução de 8×8 pixels e dez classes (dígitos de 0 a 9).

A arquitetura é uma rede MLP rasa e totalmente conectada, com 64 entradas, camadas ocultas de 64 e 32 neurônios e saída de 10 classes. O trabalho inclui análise exploratória, separação estratificada em treino/validação/teste, padronização sem vazamento de dados, treinamento em PyTorch, parada antecipada e avaliação com matriz de confusão e métricas por classe. Não são utilizadas camadas convolucionais.

**Resultado registrado no notebook:** acurácia de teste de **97,78%** (270 exemplos), comparada a 10,37% de acurácia do baseline de classe majoritária.

### Como executar

Instale Python e as dependências abaixo em um ambiente virtual:

```bash
python -m pip install jupyter numpy pandas matplotlib scikit-learn torch
```

Abra o notebook com Jupyter e execute as células em ordem. O dataset é carregado diretamente por `sklearn.datasets.load_digits`.

## Atividades

- `atividade 2/` e `Atividade 2.x/`: exercícios de tensores, NumPy, autograd, otimizadores e regressão linear.
- `Atividade 3/`: atividade prática anterior da disciplina.
