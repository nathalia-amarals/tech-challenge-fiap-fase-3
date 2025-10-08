# Documentação do Projeto de Fine-Tuning de Modelo de Linguagem

## Visão Geral
Este notebook implementa um pipeline completo para fine-tuning de um modelo de linguagem utilizando a biblioteca Unsloth. O projeto foi desenvolvido no Google Colab com suporte a GPU (T4) e foca em técnicas eficientes de treinamento de modelos de linguagem grandes (LLMs). Esse fine tunning tem o objetivo de retornar descrições mais precisas de produtos de um ecommerce.

## Requisitos do Ambiente
- Google Colab com GPU T4
- Python 3.12
- Bibliotecas principais:
  - Unsloth (versão mais recente do repositório)
  - PyTorch
  - Transformers
  - Datasets
  - TRL
  - PEFT
  - Accelerate
  - Bitsandbytes

## Estrutura do Notebook

### 1. Configuração Inicial
- Instalação das dependências necessárias
- Configuração do ambiente de execução
- Verificação da disponibilidade de GPU

### 2. Carregamento do Modelo
- Uso do Unsloth para carregar o modelo de forma eficiente
- Configuração de parâmetros de quantização (4-bit)
- Definição dos parâmetros de treinamento

### 3. Preparação dos Dados
- Carregamento do dataset
- Processamento e formatação dos dados
- Divisão em conjuntos de treino e validação
- Criação de DataLoaders

### 4. Treinamento
- Configuração dos parâmetros de treinamento
- Definição do otimizador e agendador de taxa de aprendizado
- Loop de treinamento com métricas
- Validação do modelo

### 5. Avaliação
- Métricas de desempenho
- Análise de resultados
- Geração de exemplos

### 6. Salvamento e Exportação
- Salvamento do modelo treinado
- Exportação para formato compatível com Hugging Face
- Geração de relatório final

## Dependências Principais

### Bibliotecas de Machine Learning
- `unsloth`: Para treinamento eficiente de LLMs
- `torch`: Framework de deep learning
- `transformers`: Para modelos de linguagem
- `datasets`: Para manipulação de conjuntos de dados
- `trl`: Para treinamento com Reinforcement Learning
- `peft`: Para fine-tuning eficiente de parâmetros
- `accelerate`: Para treinamento distribuído
- `bitsandbytes`: Para otimização de memória

### Bibliotecas de Suporte
- `numpy`: Computação numérica
- `pandas`: Manipulação de dados
- `tqdm`: Barras de progresso
- `matplotlib`: Visualização de dados

## Uso

Colocar o notebook no google colab, pois o código está preparado para ele.