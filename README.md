# 📚 Classificação de Desempenho Estudantil

Um projeto de Machine Learning que prevê o desempenho acadêmico de estudantes com base em fatores como horas de estudo, frequência nas aulas e horas de sono.

## 🎯 Objetivo

Desenvolver um modelo de classificação que possa prever o desempenho de um estudante (Reprovado, Regular, Bom, Excelente) baseado em três características principais:
- **Horas de estudo por dia** (0-10 horas)
- **Frequência às aulas** (50%-100%)
- **Horas de sono** (4-9 horas)

## 📊 Estrutura dos Dados

### Características (Features)
- `horas_estudo`: Número de horas estudadas por dia (0-10)
- `frequencia`: Percentual de frequência às aulas (50-100%)
- `horas_sono`: Horas de sono por noite (4-9)

### Classes de Classificação
- **0 - Reprovado**: Nota < 50
- **1 - Regular**: Nota 50-69
- **2 - Bom**: Nota 70-84
- **3 - Excelente**: Nota ≥ 85

### Fórmula de Cálculo da Nota
```
nota = (horas_estudo × 2.5) + (frequencia × 0.3) + (horas_sono × 1.2) + ruído_aleatório
```

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **pandas**: Manipulação de dados
- **numpy**: Operações numéricas
- **scikit-learn**: Modelos de Machine Learning

## 🔧 Modelos Testados

### 1. DummyClassifier (Baseline)
- **Propósito**: Modelo de comparação que faz previsões aleatórias
- **Função**: Estabelecer uma linha de base para comparação

### 2. LinearSVC (Linear Support Vector Classifier)
- **Resultado**: Melhor desempenho entre os modelos testados
- **Características**: Classificador linear eficiente

### 3. DecisionTreeClassifier
- **Variações testadas**:
  - Sem limitação de profundidade (overfitting)
  - max_depth=2, 3, 4 (controle de overfitting)

### 4. SVC (Support Vector Classifier)
- **Características**: Versão não-linear do SVM

## 📈 Resultados

O **LinearSVC** apresentou o melhor desempenho, seguido pelo SVC. A árvore de decisão sem limitação de profundidade sofreu overfitting, mas com `max_depth` controlado apresentou resultados melhores.

### Exemplo de Predição
Para um estudante com:
- 8 horas de estudo por dia
- 90% de frequência
- 7 horas de sono

O modelo LinearSVC previu classificação **"Regular"** (notas entre 50-69).

## 🔍 Conceitos de ML Demonstrados

### Overfitting
O projeto demonstra claramente o problema de overfitting quando a árvore de decisão é treinada sem limitação de profundidade, resultando em baixa performance nos dados de teste.

### Baseline Comparison
Uso do DummyClassifier como baseline para validar se os modelos realmente estão aprendendo padrões úteis nos dados.

### Hiperparâmetros
Exploração do parâmetro `max_depth` na árvore de decisão para controlar a complexidade do modelo.

## ⚙️ Configurações

- **Seed aleatória**: 2905 (para reprodutibilidade)
- **Tamanho do dataset**: 50 amostras
- **Split de dados**: 75% treino, 25% teste

## 📚 Aprendizados

Este projeto demonstra conceitos fundamentais de Machine Learning:
- Geração sintética de dados
- Classificação multiclasse
- Comparação de modelos
- Problema de overfitting e suas soluções
- Importância de um modelo baseline
