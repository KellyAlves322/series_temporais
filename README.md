# series_temporais
Previsão de demanda de táxis usando séries temporais e Machine Learning. O projeto inclui limpeza e transformação de dados, reamostragem horária, análise exploratória, criação de features temporais e treinamento de modelos como LightGBM para estimar o número de pedidos ao longo do tempo.

# 🚕 Previsão de Demanda — Sweet Lift Taxi (Time Series + ML)

Este repositório contém um projeto de previsão de demanda da empresa **Sweet Lift Taxi**, utilizando análise de séries temporais e algoritmos de Machine Learning para estimar o número de pedidos por hora.

---

## 📁 Conteúdo do Projeto

- **notebook.ipynb**
  - Descrição do problema e contexto da empresa
  - Carregamento e inspeção inicial do dataset `taxi.csv`
  - Conversão da coluna `datetime` para índice temporal
  - Reamostragem horária (`resample('1H')`)
  - Análise exploratória dos pedidos
  - Engenharia de atributos com:
    - Hora
    - Dia da semana
    - Mês
    - Sazonalidade
  - Treinamento de modelos preditivos, incluindo:
    - LightGBM Regressor
  - Avaliação do modelo com:
    - RMSE
    - Curvas comparativas previsão vs. valores reais

---

## 🧰 Bibliotecas Utilizadas

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `sklearn.model_selection`
- `sklearn.metrics`
- `lightgbm` (LGBMRegressor)

---

## 🎯 Objetivos do Projeto

- Tratar e preparar dados de séries temporais
- Criar features temporais que ajudem na previsão
- Modelar o número de pedidos por hora
- Avaliar a qualidade das previsões com métricas adequadas
- Demonstrar boas práticas de modelagem preditiva

---

## 🚀 Como Executar

1. Instale as dependências:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn lightgbm
