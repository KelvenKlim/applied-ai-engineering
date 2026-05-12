# Exemplo 00 - Classificação de Usuários com TensorFlow.js

Projeto didático desenvolvido como parte da disciplina de Redes Neurais da Pós-Graduação.

## 📋 Descrição

Este projeto demonstra a implementação de uma rede neural simples usando TensorFlow.js para classificar usuários em três categorias (premium, medium, basic) com base em características como idade, cor preferida e localização.

## 🎯 Objetivo de Aprendizado

- Compreender os conceitos básicos de redes neurais
- Aplicar normalização e one-hot encoding em dados categóricos
- Implementar um modelo sequencial com TensorFlow.js
- Entender funções de ativação (ReLU e Softmax)
- Realizar treinamento e predição com redes neurais

## 🏗️ Arquitetura da Rede

### Camada de Entrada
- **Input Shape**: 7 features
  - 1 feature numérica: idade normalizada
  - 3 features one-hot: cor (azul, vermelho, verde)
  - 3 features one-hot: localização (São Paulo, Rio, Curitiba)

### Camada Oculta
- **Neurônios**: 80
- **Ativação**: ReLU (Rectified Linear Unit)
  - Funciona como um filtro: mantém valores positivos e descarta valores zero ou negativos

### Camada de Saída
- **Neurônios**: 3 (um para cada categoria)
- **Ativação**: Softmax
  - Normaliza a saída em probabilidades que somam 100%
  - Retorna: [prob_premium, prob_medium, prob_basic]

## ⚙️ Configuração do Modelo

- **Optimizer**: Adam (Adaptive Moment Estimation)
  - Ajusta os pesos de forma eficiente
  - Aprende com histórico de erros e acertos

- **Loss Function**: Categorical Crossentropy
  - Compara a predição do modelo com a resposta correta
  - Ideal para classificação multi-classe

- **Métricas**: Accuracy

## 📊 Dataset de Treinamento

```javascript
// Exemplo de pessoas para treino
Erick: 30 anos, azul, São Paulo → premium
Ana:   25 anos, vermelho, Rio   → medium
Carlos: 40 anos, verde, Curitiba → basic
```

### Normalização dos Dados

A idade é normalizada usando min-max scaling:
```
idade_normalizada = (idade - idade_min) / (idade_max - idade_min)
```

As features categóricas usam **one-hot encoding**:
- Cor: `[azul, vermelho, verde]` → `[1,0,0]` ou `[0,1,0]` ou `[0,0,1]`
- Localização: `[SP, Rio, Curitiba]` → `[1,0,0]` ou `[0,1,0]` ou `[0,0,1]`

## 🚀 Como Executar

### Pré-requisitos
- Node.js instalado
- npm ou yarn

### Instalação

```bash
# Instalar dependências
npm install
```

### Executar o projeto

```bash
# Modo watch (reinicia automaticamente ao salvar)
npm start

# Ou executar diretamente
node index.js
```

## 📝 Exemplo de Uso

```javascript
// Nova pessoa para classificar
const pessoa = { 
    nome: 'zé', 
    idade: 28, 
    cor: 'verde', 
    localizacao: "Curitiba" 
}

// Normalizar dados da mesma forma que o treino
const pessoaTensorNormalizado = [
    [0.2, 1, 0, 0, 0, 1, 0]
    // [idade_norm, azul, vermelho, verde, SP, Rio, Curitiba]
]

// Fazer predição
const predictions = await predict(model, pessoaTensorNormalizado)

// Resultado: probabilidades para cada categoria
// premium (45.23%)
// medium (32.45%)
// basic (22.32%)
```

## 🧠 Conceitos Importantes

### ReLU (Rectified Linear Unit)
- Função de ativação que permite apenas valores positivos
- Ajuda a rede a aprender padrões não-lineares
- Computacionalmente eficiente

### Softmax
- Converte valores brutos em probabilidades
- Garante que a soma de todas as probabilidades seja 1 (100%)
- Ideal para classificação multi-classe

### Epochs
- Quantidade de vezes que o modelo vê todo o dataset
- Neste exemplo: 100 epochs
- Mais epochs = mais aprendizado (até certo ponto)

### Shuffle
- Embaralha os dados a cada epoch
- Evita viés de ordem dos dados
- Melhora a generalização do modelo

## 📚 Tecnologias

- **TensorFlow.js Node**: ^4.22
- **Node.js**: Runtime JavaScript

## 💡 Observações

- Dataset pequeno (apenas 3 exemplos) é apenas para fins didáticos
- Em produção, quanto mais dados, melhor a precisão do modelo
- A quantidade de neurônios (80) foi escolhida devido ao dataset pequeno
- Para datasets maiores, ajuste a arquitetura conforme necessário

## 📖 Recursos Adicionais

- [TensorFlow.js Documentation](https://www.tensorflow.org/js)
- [TensorFlow.js Tutorials](https://www.tensorflow.org/js/tutorials)
- [Neural Networks Explained](https://www.3blue1brown.com/topics/neural-networks)

---

**Disciplina**: Redes Neurais  
**Curso**: Pós-Graduação: Engenharia de IA Aplicada  
**Exemplo**: 00 - Introdução à Classificação com Redes Neurais
